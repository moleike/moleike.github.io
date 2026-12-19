---
title: "Designing a zero-boilerplate Haskell FFI for Jsonnet with GADTs"
date: 2026-12-10
description: "Some thoughts on building apps with Nix"
draft: false
tags:
  - haskell
  - jsonnet
  - compilers
  - performance
  - FFI
  - GADTs
---

Six years ago, I started writing [haskell-jsonnet][haskell-jsonnet], a
[Jsonnet][jsonnet] interpreter in Haskell. Jsonnet is a data-templating language
that extends JSON's data model with first-class functions, (open-recursive)
object mixins and call-by-need evaluation, which together scale nicely to large
configurations. Unlike traditional scripting languages, it enforces purity and
restricts I/O, ensuring configuration builds are reproducible. These and other
features are detailed in a _semi_-formal [specification][spec] that includes an
evaluation semantics.

[jsonnet]: https://jsonnet.org

Back when I first started haskell-jsonnet, the project wasn’t much more than a
toy interpreter, and performance was _very_ poor. After leaving it on the back
burner for over five years, I recently picked it back up and re-implemented
several bits, getting decent performance at last. Benchmarking the current
version, however, pointed to perhaps the last clear bottleneck: the standard
library.

Following the official specification, the bulk of `std.jsonnet` is self-hosted
in roughly 1,700 lines of pure Jsonnet, backed by a small kernel of built-in
primitives for things like reflection, numerics, and hashing functions.
Self-hosting makes bootstrapping easy, but searching, sorting, string
manipulation or data marshalling methods like `std.manifestYamlDoc` would
benefit from reusing the Haskell ecosystem. Moving toward a mostly native `std`
meant building a proper foreign function interface (FFI) between Haskell and
Jsonnet.

[spec]: https://jsonnet.org/ref/spec.html
[haskell-jsonnet]: https://github.com/moleike/haskell-jsonnet


## Introduction: Jsonnet functions

To motivate a bit what we are trying to do, suppose we have a small helper,
`padLeft`, that we use for generating uniform identifiers:

```jsonnet
local padLeft(str, len, ch=' ') =
  local aux(w, acc) =
    if w <= 0 then acc else aux(w - 1, ch + acc);
  aux(len - std.length(str), str);
```

Here `aux` iterates one character at a time, allocating a new string on every
`ch + acc`. Moving helpers like this—or hot functions in Jsonnet's self-hosted
`std.jsonnet`—to Haskell avoids that interpreter overhead:

```haskell
import Data.Text qualified as T

padLeft :: Text -> Int -> Char -> Text
padLeft s n c = T.justifyRight n c s
```

In Jsonnet, we can register native extensions via `std.native`:

```jsonnet
local padLeft = std.native('padLeft');

local nodeName = 'worker-%s' % padLeft(std.toString(i + 1), 3, '0');
// generates worker-001, etc.
```

We can see, however, an impedance mismatch between Jsonnet and Haskell in the
type of `padLeft`. Jsonnet is dynamically typed, and its values—a superset of
JSON—are coarser than Haskell's: a `Char` must map to a string of length one,
and an `Int` to an integral `Double`.

#### Jsonnet Values

Under the hood, the interpreter desugars Jsonnet into a small core AST, `Core`,
and evaluates it in a monad `EvalM`. Because Jsonnet is lazy, expressions
evaluate to weak-head normal form (`whnf :: Core -> EvalM Value`), keeping
delayed computations in `VThunk` until forced with `forceWHNF :: Value
-> EvalM Value`:

```haskell
data Value
    = VNull
    | VBool Bool
    | VNum Double
    | VStr Text
    | VObj Object Cache
    | VArr (Vector Value)
    | VThunk Thunk
    | VClos Env [(Name, Maybe Core)] Core
```

Jsonnet functions evaluate to AST closures (`VClos`), so we need a new
constructor on `Value` for native Haskell functions. The evaluator knows
nothing about `Text`, `Int`, or `Char`--it only deals in `Value`. And because
Haskell functions are curried (`Text -> (Int -> (Char -> Text))`), even a
three-argument function like `padLeft` is just a chain of unary functions. That
gives us the simplest possible starting point:

```haskell {hl_lines=[4]}
data Value
    = ...
    | VClos Env [(Name, Maybe Core)] Core
    | VFun (Value -> Value)
```

## Projecting and Injecting Values

Marshaling between Haskell types and Value splits naturally into two
typeclasses:

```haskell
class Proj a where
    proj :: Value -> EvalM a

class Inj a where
    inj :: a -> Value

```

```haskell
instance Inj Value where
    inj = id

instance Proj Value where
    proj = Value.forceWHNF

instance Inj Double where
    inj = VNum

instance Proj Double where
    proj v = Value.forceWHNF v >>= \case
        VNum n -> pure n
        other -> throwTypeMismatch "number" other
```

Which we can think of as a partial bijection:

 - `inj :: a -> Value` is pure and total (embedding a known Haskell type into
   Value cannot fail).
 - `proj :: Value -> EvalM a` is monadic and fallible (`EvalM` derives
   `MonadThrow`). Jsonnet is lazy and dynamically typed, so `proj` must call
   `forceWHNF` and throws a `TypeMismatch` on the wrong constructor.

#### Enforcing narrower invariants

`Proj` isn't limited to checking top-level Values, instances can be composed to
enforce stricter Haskell types. Because Jsonnet has no character primitive,
`Proj Char` builds on `Proj Text` and accepts only single-character strings:

```haskell
instance Inj Text where
    inj = VStr

instance Proj Text where
    proj v = Value.forceWHNF v >>= \case
        VStr s -> pure s
        other -> throwTypeMismatch "string" other

instance Inj Char where
    inj = VStr . T.singleton

instance Proj Char where
    proj v = do
        s <- proj v
        case T.uncons s of
            Just (c, rest) | T.null rest -> pure c
            _ -> throwTypeMismatch "single-character string" (VStr s)
```

`Proj Int` does the same for integral `Double`.
   
#### Lifting functions

With data crossing the boundary cleanly, how do we lift a plain Haskell function
like `padLeft :: Text -> Int -> Char -> Text` into a Value?

Since Haskell functions are curried, a single recursive `Inj` instance for `a -> b`
handles any arity--except a pure VFun immediately gets in the way:

```haskell
instance (Proj a, Inj b) => Inj (a -> b) where
    inj f = VFun $ \v ->
        inj . f <$> proj v
        -- Couldn't match expected type 'Value' with actual type 'EvalM Value'
```

Because `proj` runs in `EvalM`--and native primitives themselves can throw
runtime errors--applying a native function cannot be pure. VFun has to return
`EvalM Value`:

```haskell
data Value
    = ...
    | VClos Env [(Name, Maybe Core)] Core
    | VFun (Value -> EvalM Value)
```

#### Wiring up `std`

In Jsonnet, `std` is an ordinary `Object` whose methods are hidden fields
(`::`), keeping standard library functions out of serialized JSON. A small
helper pairing `inj` with `Field.mkHiddenField` lets us populate it:

```haskell
(~>) :: Inj a => Text -> a -> (Text, Field)
name ~> x = (name, Field.mkHiddenField (inj x))
```

With instances for `Double`, `Int`, `Char`, and `Text`—together with the arrow
instance—we can already build a small native replacement for part of `std`
straight from `base`:

```haskell
std :: Object
std = Object.fromList
    [ "codepoint" ~> ord
    , "char"      ~> chr
    , "sin"       ~> sin @Double
    ]
```

This covers:

- Unicode conversions (`ord :: Char -> Int` and `chr :: Int -> Char`).
- Polymorphic math functions like `sin :: Floating a => a -> a` (instantiating
  `a` at `Double` via `TypeApplications`).
  
#### Collections

Jsonnet arrays are backed by `VArr (Vector Value)`, so marshaling `Vector a` maps
`inj` and `proj` across elements:

```haskell
instance Inj a => Inj (Vector a) where
    inj = VArr . V.map inj

instance Proj a => Proj (Vector a) where
    proj v = Value.forceWHNF v >>= \case
        VArr xs -> V.mapM proj xs
        other   -> throwTypeMismatch "array" other
```

Instantiating `a` to `Value` gives us `"reverse" ~> V.reverse @Value`, reversing
the array without projecting elements. Delegating `[a]` to `Vector a` via
`V.fromList` and `V.toList` (alongside `Word8`) likewise unlocks `"encodeUTF8"`
and `"decodeUTF8"`.

#### Monadic primitives

Not every builtin is pure, e.g. `std.parseJson` should fail at runtime on
malformed input . Because VFun already returns `EvalM Value`, an overlapping
instance handles a terminal `EvalM` result directly:

```haskell
instance {-# OVERLAPPING #-} (Proj a, Inj b) => Inj (a -> EvalM b) where
    inj f = VFun $ \v -> proj v >>= fmap inj . f
```

`Inj (a -> b)` _peels off_ curried arguments until the final arrow matches here,
so monadic functions of any arity work.

For `std.parseJson`, we use `aeson` to decode the JSON input:

```haskell
import qualified Data.Aeson as JSON
```

Rather than writing a `FromJSON` instance for our own `Value` type, we define
an `Inj JSON.Value` instance and let `aeson` decode via its existing
`FromJSON JSON.Value` instance. Paired with `Proj ByteString`, `std.parseJson`
maps straight to `JSON.throwDecodeStrict @JSON.Value @EvalM`
(`throwDecodeStrict :: (FromJSON a, MonadThrow m) => ByteString -> m a`).
Because `throwDecodeStrict` reports failures via `MonadThrow` (throwing an
`AesonException`), decoding errors are routed directly through `EvalM`'s error
handling.



#### Higher-order functions

Builtins like `std.filter(func, arr)` take a Jsonnet callable, which means
*projecting* a `Value` into a Haskell function. Since invoking a Jsonnet
function runs in `EvalM`, we project into `a -> EvalM b`:

```haskell
instance (Inj a, Proj b) => Proj (a -> EvalM b) where
    proj v = Value.forceWHNF v >>= \case
        VFun f -> pure $ \x -> proj =<< f (inj x)
        VClos env ps body -> pure $ \x -> proj =<< whnfClos ps body env [inj x]
        other -> throwTypeMismatch "function" other
```

Constraints flip contravariantly--`(Inj a, Proj b)` instead of `(Proj a, Inj
b)`--and forcing v up front rejects non-functions immediately, even on an empty
array.

Here `whnfClos` is the evaluator's closure-application. With that, `filterM ::
Monad m => (a -> m Bool) -> Vector a -> m (Vector a)`, can be instantiated as
`V.filterM @EvalM @Value`.

#### Beyond positional arguments

We can cover a lot of ground with the scaffolding we've done, and so we could
certainly stop here.

```haskell
std :: Object
std = Object.fromList
    [ "codepoint"  ~> ord
    , "char"       ~> chr
    , "sin"        ~> sin @Double
    , "encodeUTF8" ~> B.unpack . T.encodeUtf8
    , "decodeUTF8" ~> T.decodeUtf8 . B.pack
    , "reverse"    ~> V.reverse @Value
    , "parseJson"  ~> JSON.throwDecodeStrict @JSON.Value @EvalM
    , "filter"     ~> V.filterM @EvalM @Value
    ]
```

However, there is a problem: this approach assumes only positional arguments.

## Unifying closures

So far, `Value` has two separate constructors for functions:

```haskell {hl_lines=[3,4]}
data Value
    = ...
    | VClos Env [(Name, Maybe Core)] Core
    | VFun (Value -> EvalM Value)
```

Let's look at how `VClos` works. Evaluating a Jsonnet function definition
simply captures its lexical `Env`, parameter list `[(Name, Maybe Core)]`, and
body `Core` in `VClos`. Nothing runs until the function is applied.

Going back to `padLeft`, call sites can mix positional arguments, named
arguments, and omitted defaults:

```jsonnet
padLeft('42', 5)                 // "   42"
padLeft('42', 5, ch='0')         // "00042"
padLeft(len=5, str='42', ch='0') // "00042"
```

Instead of applying one argument at a time, Jsonnet passes all call-site
arguments together as a list of positional or named values:

```haskell
data Arg a = Pos a | Named Name a
```

When evaluating a function call, the interpreter forces the callee and
dispatches on `Value`:

```haskell
apply :: Value -> [Arg Value] -> EvalM Value
apply (VClos env params body) args = whnfClos env params body args
apply (VFun g)                args = ... -- peel positional args into g
apply v                       _    = throwTypeMismatch "function" v
```

Having two constructors for the same concept already feels wrong: every place
that invokes a function—both `apply` in the evaluator and our `Proj` instance
for callbacks—has to branch on `VClos` and `VFun` separately, bridging two
different calling conventions.

In the `VClos` branch, `whnfClos` aligns the call-site arguments against the
declared parameters, binds them (or their `Maybe Core` defaults) into `env`,
and evaluates `body`:

```haskell
whnfClos :: Env -> [(Name, Maybe Core)] -> Core -> [Arg Value] -> EvalM Value
whnfClos env params body args = do
    aligned <- alignArgs (map fst params) args
    env' <- bindParams params aligned env
    withEnv env' (whnf body)
```

The matching itself lives in `alignArgs`:

```haskell
alignArgs :: Traversable t => t Name -> [Arg a] -> EvalM (t (Maybe a))
```

Given parameter names like `["str", "len", "ch"]`, `alignArgs` consumes
positional arguments first and looks up remaining parameters by name, producing
`Just v` when supplied and `Nothing` when omitted (or failing in `EvalM` on
unknown, duplicate, or excess arguments). Making `alignArgs` polymorphic in
`Traversable t` and `a` lets the type do real work: 
Because `t` is only `Traversable`, `alignArgs` must preserve its exact shape
(one `Maybe a` slot per declared parameter, never the length of `[Arg a]`), and
because `a` is abstract, it cannot inspect or prematurely force any argument
`Value`s. Parametricity for the win!

Now look at `whnfClos` partially applied to a closure's fields:
`whnfClos env params body` already has type `[Arg Value] -> EvalM Value`. If we
widen `VFun` to accept `[Arg Value]` directly, `VClos` disappears altogether:

```haskell {hl_lines=[3]}
data Value
    = ... -- VClos is gone!
    | VFun ([Arg Value] -> EvalM Value)
```

Evaluating a Jsonnet function literal now constructs
`VFun (whnfClos env params body)` up front. Every callable in the
runtime—whether defined in Jsonnet or Haskell—shares a single representation,
and `apply` collapses to `VFun f -> f args`.

To keep our curried Haskell functions compiling with the new `VFun`, we use a
simple factory `mkFun` to peel `Pos` arguments one at a time across nested
`VFun`s:

```haskell
mkFun :: (Value -> EvalM Value) -> Value
mkFun g = VFun $ \case
    [Pos x] -> g x >>= forceWHNF
    Pos x : rest -> g x >>= forceWHNF >>= \case
        VFun k -> k rest
        v      -> throwTypeMismatch "function" v
    Named k _ : _ -> throwE (BadParam k)
    [] -> throwE TooFewArgs

instance (Proj a, Inj b) => Inj (a -> b) where
    inj f = mkFun $ \v -> inj . f <$> proj v
```

Put `whnfClos` and `mkFun` side by side, though, and the gap jumps right out:
`whnfClos` runs `alignArgs` to resolve named arguments and defaults, while
`mkFun` has no parameter metadata at all—`padLeft('42', 5, ch='0')` fails on
`Named`, and `padLeft('42', 5)` returns a partially applied `VFun` instead of
defaulting `ch` to `' '`.

To put native functions on equal footing with Jsonnet closures, `mkFun` needs
parameter names and typed default values up front so it can run `alignArgs` too.
