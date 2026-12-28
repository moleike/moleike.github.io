---
title: "Designing a zero-boilerplate Haskell FFI for Jsonnet with GADTs"
date: 2026-12-24
description: "Building a type-safe, zero-boilerplate Haskell FFI for Jsonnet"
draft: false
discussion_id: 29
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
that extends JSON's data model with first-class functions and object mixins. It
is pure and hermetic, so configuration outputs are reproducible, and---like
Haskell---it uses call-by-need evaluation. Its core language and evaluation
semantics are laid out in a _semi_-formal [specification][spec].

[jsonnet]: https://jsonnet.org

Back when I first started `haskell-jsonnet`, the project wasn't much more than a
toy interpreter, and performance was _very_ poor. After leaving it on the back
burner for over five years, I recently picked it back up and re-implemented
several bits, getting decent performance at last. Benchmarking and profiling the
current version, however, pointed to perhaps the last clear bottleneck: the
standard library.

Following the official specification, the bulk of `std.jsonnet` is self-hosted
in roughly 1,700 lines of pure Jsonnet, backed by a small kernel of built-in
primitives for things like reflection, numerics, and hashing functions.
Self-hosting makes bootstrapping easy, but searching, sorting, string
manipulation, or data-marshaling methods like `std.manifestYamlDoc` would
benefit from reusing functions on Hackage. Moving toward a mostly
native `std` meant building a proper foreign function interface (FFI) between
Haskell and Jsonnet.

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
`ch + acc`. Jsonnet is meant for describing configuration, not low-level string
manipulation---helpers like this (and hot functions in Jsonnet's self-hosted
`std.jsonnet`) are better written natively in Haskell, where we avoid
interpreter overhead:

```haskell
import Data.Text qualified as T

padLeft :: Text -> Int -> Char -> Text
padLeft s n c = T.justifyRight n c s
```

In Jsonnet, we can register native extensions via `std.native`:

```jsonnet
local padLeft = std.native('padLeft');

local nodeName(i) = 'worker-%s' % padLeft(std.toString(i), 3, ch='0');
// generates worker-001, etc.
```

Comparing the two definitions of `padLeft`, however, exposes a two-part
impedance mismatch between Jsonnet and Haskell:

- **Values and types:** Jsonnet is dynamically typed and its value model---a
  superset of JSON---has fewer distinct primitive types than Haskell's: mapping
  `Char` to a one-character string and `Int` to a `Double` with no fractional
  part.

- **Calling conventions:** Jsonnet functions are _n_-ary, supporting both
  positional and named arguments (`ch='0'`) as well as default values (`ch='
  '`). Haskell functions are curried and positional: formal parameter names
  (`s`, `n`, `c`) stay local to the definition, so callers cannot reorder
  arguments or rely on defaults.

### Jsonnet values

Under the hood, the interpreter desugars Jsonnet into a small core AST, `Core`,
and evaluates it in a monad `EvalM`. Because Jsonnet is lazy, expressions
evaluate to weak-head normal form (`whnf :: Core -> EvalM Value`), keeping
delayed computations in `VThunk` until forced with `Value.forceWHNF :: Value ->
EvalM Value`:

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

`VClos` holds a Jsonnet AST closure, so it can only represent functions written
in Jsonnet. For native Haskell functions, we use HOAS---embedding them
directly in `Value` as host-language functions rather than syntax. Because
Jsonnet is _uni-typed_, `a -> b` collapses to `Value -> Value`:

```haskell {hl_lines=[4]}
data Value
    = ...
    | VClos Env [(Name, Maybe Core)] Core
    | VFun (Value -> Value)
```

## Projecting and injecting values

Marshaling between Haskell types and `Value` splits naturally into two
typeclasses:

```haskell
class Proj a where
    proj :: Value -> EvalM a

class Inj a where
    inj :: a -> Value
```

We can think of the pair as a partial bijection:

- `inj :: a -> Value` is pure and total (embedding a known Haskell type into
  `Value` cannot fail).
- `proj :: Value -> EvalM a` is monadic and fallible (`EvalM` derives
  `MonadThrow`). Jsonnet is lazy and dynamically typed, so projecting into a
  concrete type must call `Value.forceWHNF` and throw a `TypeMismatch` on the
  wrong constructor:

```haskell
instance Inj Double where
    inj = VNum

instance Proj Double where
    proj v = Value.forceWHNF v >>= \case
        VNum n -> pure n
        other  -> throwTypeMismatch "number" other
```

For `Value` itself, `inj` and `proj` are identities. Crucially, `proj @Value` is
`pure` rather than `Value.forceWHNF`, keeping thunks unevaluated when a function
passes raw `Value`s around without inspecting them:

```haskell
instance Inj Value where
    inj = id

instance Proj Value where
    proj = pure
```

### Enforcing narrower invariants

`Proj` isn't limited to checking top-level `Value`s; instances can be composed
to enforce stricter Haskell types. Because Jsonnet has no character primitive,
`Proj Char` builds on `Proj Text` and accepts only single-character strings:

```haskell
instance Inj Text where
    inj = VStr

instance Proj Text where
    proj v = Value.forceWHNF v >>= \case
        VStr s -> pure s
        other  -> throwTypeMismatch "string" other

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

### Function types

With instances for ground types in place, we can define one for the arrow type
`(->)`. Because `(->)` is right-associative, a single recursive `Inj (a -> b)`
instance handles any arity---except a pure `VFun` immediately gets in the way:

```haskell
instance (Proj a, Inj b) => Inj (a -> b) where
    inj f = VFun $ \v ->
        proj v >>= \x -> pure (inj (f x))
    -- Couldn't match expected type 'Value' with actual type 'EvalM Value'
```

Because `proj` runs in `EvalM`---and native primitives themselves can throw
runtime errors---applying a native function cannot be pure. `VFun` has to return
`EvalM Value`:

```haskell {hl_lines=[4]}
data Value
    = ...
    | VClos Env [(Name, Maybe Core)] Core
    | VFun (Value -> EvalM Value)
```

With that change, `Inj (a -> b)` above typechecks as written.

### Wiring up `std`

In Jsonnet, `std` is an ordinary `Object` whose methods are hidden fields
(`::`), keeping standard library functions out of serialized JSON. A small
low-precedence operator pairing `inj` with `Field.mkHiddenField` lets us
populate it:

```haskell
infix 0 ~>

(~>) :: Inj a => Text -> a -> (Text, Field)
name ~> x = (name, Field.mkHiddenField (inj x))
```

With instances for `Double`, `Int`, `Char`, and `Text`---together with the arrow
instance---we can already build a small native replacement for part of `std`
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

### Collections

Jsonnet arrays are backed by `VArr (Vector Value)`, so marshaling `Vector a`
maps `inj` and `proj` across elements:

```haskell
instance Inj a => Inj (Vector a) where
    inj = VArr . V.map inj

instance Proj a => Proj (Vector a) where
    proj v = Value.forceWHNF v >>= \case
        VArr xs -> V.mapM proj xs
        other   -> throwTypeMismatch "array" other
```

Instantiating `a` to `Value` gives us `"reverse" ~> V.reverse @Value`, reversing
the array without forcing its elements.

### Monadic primitives

Not every builtin is pure, e.g. `std.parseJson` should fail at runtime on
malformed input. Because `VFun` already returns `EvalM Value`, an overlapping
instance handles a terminal `EvalM` result directly:

```haskell
instance {-# OVERLAPPING #-} (Proj a, Inj b) => Inj (a -> EvalM b) where
    inj f = VFun $ \v -> proj v >>= fmap inj . f
```

`Inj (a -> b)` _peels off_ curried arguments until the final arrow matches here,
so monadic functions of any arity work.

For `std.parseJson`, we delegate JSON parsing to `aeson` (`Data.Aeson` imported
qualified as `JSON`). Rather than writing a `FromJSON` instance for our own
`Value` type, we decode into `JSON.Value` and define `Inj JSON.Value` to convert
the result. Because `aeson`---like many Haskell parsing, hashing, and encoding
libraries---operates on `ByteString`, a `Proj ByteString` instance bridges
Jsonnet strings to UTF-8 bytes:

```haskell
instance Proj ByteString where
    proj = fmap encodeUtf8 . proj
```

With that in place, `std.parseJson` maps straight to
`JSON.throwDecodeStrict @JSON.Value @EvalM`
(`throwDecodeStrict :: (FromJSON a, MonadThrow m) => ByteString -> m a`),
routing `AesonException` failures directly through `EvalM`'s error handling via
`MonadThrow`.

### Higher-order functions

`std.makeArray(sz, func)` is one of the built-in primitives that the runtime
must provide, and one of the many `std` functions that take a function as an
argument. Since parameters are always projected from `Value`s via `Proj`,
higher-order functions need no special treatment---just a `Proj` instance for
function types. And because invoking a Jsonnet function runs in `EvalM`, we
project into `a -> EvalM b`:

```haskell
instance (Inj a, Proj b) => Proj (a -> EvalM b) where
    proj v = Value.forceWHNF v >>= \case
        VFun f            -> pure $ \x -> proj =<< f (inj x)
        VClos env ps body -> pure $ \x -> proj =<< whnfClos env ps body [Pos (inj x)]
        other             -> throwTypeMismatch "function" other
```

Constraints flip---`(Inj a, Proj b)` instead of `(Proj a, Inj b)`---and forcing
`v` up front rejects non-functions immediately, even when `sz` is `0`. Here
`whnfClos` applies an AST closure (`Pos` wraps a positional argument, explained
next).

Because `EvalM` sits right after the first arrow, `Proj (a -> EvalM b)` only
matches unary callbacks---unlike `Inj (a -> b)`, it can't recurse into `a -> (b
-> EvalM c)`. In practice, `std` only needs unary and binary callbacks anyway.

With that, `Vector`'s `generateM :: Monad m => Int -> (Int -> m a) -> m (Vector
a)` gives us `std.makeArray` directly as `V.generateM @EvalM @Value`.

### Beyond positional arguments

We can cover a lot of ground with the scaffolding we've done, and so we could
certainly stop here.

```haskell
import Data.Aeson qualified as JSON
import Data.Vector qualified as V

std :: Object
std = Object.fromList
    [ "codepoint"  ~> ord
    , "char"       ~> chr
    , "sin"        ~> sin @Double
    , "reverse"    ~> V.reverse @Value
    , "parseJson"  ~> JSON.throwDecodeStrict @JSON.Value @EvalM
    , "makeArray"  ~> V.generateM @EvalM @Value
    ]
```

However, we still have a mismatch: we can only pass positional arguments, and
that is just half the story.

## A unified closure constructor

Going back to `padLeft`, call sites can mix positional arguments, named
arguments, and omitted defaults:

```jsonnet
padLeft('42', 5)                 // "   42"
padLeft('42', 5, ch='0')         // "00042"
padLeft(len=5, str='42', ch='0') // "00042"
```

Instead of applying one argument at a time, Jsonnet passes all actual arguments
together as a list of positional or named values:

```haskell
data Arg a = Pos a | Named Name a -- 'Name' is a type alias for 'Text'
```

When evaluating a function call, the interpreter forces the callee and
dispatches on `Value`---branching on `VClos` for Jsonnet closures and `VFun` for
curried Haskell functions:

```haskell
apply :: Value -> [Arg Value] -> EvalM Value
apply (VClos env params body) args = whnfClos env params body args
apply (VFun g)                args = whnfFun g args
apply v                       _    = throwTypeMismatch "function" v
```

Having two constructors for the same concept already feels wrong: every place
that invokes a function---both `apply` in the evaluator and our `Proj` instance
for callbacks---has to branch on `VClos` and `VFun` separately, bridging two
different calling conventions.

### Parametric argument alignment

Let's look at those two branches, starting with `whnfClos`. In `VClos`,
parameter defaults are unevaluated `Core` expressions while arguments arrive as
`Value`s. To evaluate a call, `whnfClos` wraps each default in a lazy thunk
(`mkThunk :: Env -> Core -> Value`), aligns `args` against `params` to obtain
one `Value` per parameter, and evaluates `body` over the extended lexical
environment (`env'`):

```haskell
whnfClos :: Env -> [(Name, Maybe Core)] -> Core -> [Arg Value] -> EvalM Value
whnfClos env params body args = do
    vals <- alignArgs [(k, mkThunk env <$> def) | (k, def) <- params] args
    let env' = extend (zip (map fst params) vals) env
    withEnv env' (whnf body)
```

Parameter matching happens in `alignArgs` (implementation omitted for brevity):

```haskell
alignArgs :: Traversable f => f (Name, Maybe a) -> [Arg a] -> EvalM (f a)
```

`alignArgs` consumes `Pos` arguments in order, matches `Named` arguments by
parameter name, falls back to the parameter's default when omitted, and fails in
`EvalM` on unknown, duplicate, excess, or missing required arguments. By
parametricity, leaving `a` unconstrained ensures `alignArgs` never inspects or
forces any `Value`s, while abstracting over `Traversable f` preserves the
parameter structure (keeping `zip` safe) and lets us reuse `alignArgs` beyond
plain lists shortly.

`whnfFun`, by contrast, only sees a unary `Value -> EvalM Value`, so it can only
feed `Pos` arguments one at a time across nested `VFun`s and reject `Named`
ones:

```haskell
whnfFun :: (Value -> EvalM Value) -> [Arg Value] -> EvalM Value
whnfFun g = \case
    Pos x : []    -> g x
    Pos x : rest  -> g x >>= flip apply rest
    Named k _ : _ -> throwM (BadParam k) -- for now, a workaround
    []            -> throwM TooFewArgs
```

Calling a native `padLeft('42', 5, ch='0')` fails on `Named`, and `padLeft('42',
5)` returns a partially applied `VFun` instead of defaulting `ch` to `' '`.

### Merging `VClos` into `VFun`

Partially applied, both `whnfClos env params body` and `whnfFun g` have type
`[Arg Value] -> EvalM Value`. Widening `VFun` to accept `[Arg Value]` directly
lets us unify the two constructors:

```haskell {hl_lines=[3]}
data Value
    = ... -- VClos is gone!
    | VFun ([Arg Value] -> EvalM Value)
```

Jsonnet function literals now construct `VFun (whnfClos env params body)` up
front, while `whnfFun` moves out of the evaluator and into `Inj (a -> b)`:

```haskell
instance (Proj a, Inj b) => Inj (a -> b) where
    inj f = VFun $ whnfFun (proj >=> pure . inj . f)
```

Every callable now handles `[Arg Value]` where its `VFun` is constructed:
`apply` reduces to `VFun f -> f args`, `Proj (a -> EvalM b)` collapses to a
single `VFun` branch passing `[Pos (inj x)]`, and supporting named and default
arguments for native functions becomes purely an `Inj` problem, outside the
evaluator.

## Typed signatures with a GADT

A `VClos` already carries its parameter names and defaults from the AST, but a
Haskell function has no such metadata. `Inj (a -> b)` only sees types: two
functions of type `Int -> Int -> Int` can have completely different parameter
names and defaults. To support Jsonnet's calling convention, we have to supply
that signature explicitly.

Unlike `whnfClos`, where every default is a `Core` expression, a plain list
`[(Name, Maybe a)]` won't work: parameter types are heterogeneous (`Text`,
`Int`, `Char`), and hiding `a` behind an existential wrapper would sever the
link to the Haskell function's type. Instead, we can capture a function's
parameters in a GADT indexed by the function type itself:

```haskell
infixr 2 :::

data Sig f where
    Ret   :: Inj r => Sig r
    (:::) :: Proj a => (Name, Maybe a) -> Sig b -> Sig (a -> b)
```

`Ret` captures `Inj r` at the return type, while `(:::)` right-associates like
`(->)`, pairing a parameter's name and optional default with `Proj a` and
prepending `a ->` to the index:

```haskell
Ret                                      :: Sig Bool
("n", Nothing) ::: Ret                   :: Sig (Int -> Bool)
("s", Nothing) ::: ("n", Just 0) ::: Ret :: Sig (Text -> Int -> Bool)
```

On their own, these signatures are polymorphic---`Nothing`, numeric literals
like `0`, and `Ret` leave the parameter and return types open unless we pin them
down with a type annotation. Instead of annotating signatures by hand, we can
pair a function with its signature in a new type:

```haskell
infix 1 :#

data Fn f = f :# Sig f
```

Because both fields share `f`, the Haskell function and signature are in
lockstep. An `Inj (Fn f)` instance can then replace `Inj (a -> b)`, injecting
_signed_ functions into `Value` through the same typeclass as everything else.

### Revisiting `alignArgs`

Just as closures and native functions share `VFun`, we want `Inj (Fn f)` to
reuse `alignArgs`, which already works over any `Traversable`:

```haskell
alignArgs :: Traversable f => f (Name, Maybe a) -> [Arg a] -> EvalM (f a)
```

As written, `alignArgs` expects defaults of type `a`. Since arguments
arrive as `[Arg Value]`, that forces defaults to be `Value`s too: fine for
`whnfClos`, where `Core` defaults become `Value` thunks, but not for `Sig`,
where defaults have native Haskell types like `Int` or `Char`.

We can decouple the two by having `alignArgs` only match arguments to parameter
names, leaving unapplied parameters as `Nothing` to be handled elsewhere:

```haskell
alignArgs :: Traversable f => f Name -> [Arg a] -> EvalM (f (Maybe a))
```

Adapting `whnfClos` is a simple change: it passes just the parameter names to
`alignArgs` and resolves any `Nothing` from its `Core` defaults afterward.

Next, to pass `Sig` to `alignArgs`, we need `Sig` to be `Traversable`.
Generalizing `Name` to a trailing type parameter `p` lets GHC derive the
instance (via `DeriveTraversable` and `StandaloneDeriving`), while `Fn f` fixes
`p` to `Name`:

```haskell
data Sig f p where
    Ret   :: Inj r => Sig r p
    (:::) :: Proj a => (p, Maybe a) -> Sig b p -> Sig (a -> b) p

deriving instance Functor     (Sig f)
deriving instance Foldable    (Sig f)
deriving instance Traversable (Sig f)

data Fn f = f :# Sig f Name
```

As a bonus, having `Sig` be `Foldable` (required for `Traversable`) gives us
`length sig` for free---useful for supporting Jsonnet's `std.length` on native
functions (`VFun` also stores its arity, omitted in the post for brevity).

Specialized to `Sig f`, `alignArgs` now has type:

```haskell
alignArgs :: Sig f Name -> [Arg Value] -> EvalM (Sig f (Maybe Value))
```

To resolve a single parameter, arguments override defaults, and `(<|>)` on
`Maybe` does just that:

```haskell
resolveArg :: Proj a => Maybe Value -> Maybe a -> EvalM a
resolveArg mVal mDef =
    fromMaybe (throwM TooFewArgs) (proj <$> mVal <|> pure <$> mDef)
```

With `resolveArg` in place, `Inj (Fn f)` aligns the arguments over `Sig` and
steps through the signature, applying the function to each resolved argument:

```haskell
instance Inj (Fn f) where
    inj (f :# sig) = VFun (alignArgs sig >=> flip go f)
      where
        go :: Sig g (Maybe Value) -> g -> EvalM Value
        go Ret                     x = pure (inj x)
        go ((mVal, mDef) ::: rest) g = resolveArg mVal mDef >>= go rest . g
```

We can now pin down `padLeft` to a version that supports positional and named
arguments:

```haskell
padLeft :#
    ("str", Nothing) ::: ("len", Nothing) ::: ("ch", Just ' ') ::: Ret
```

### Difference-list signatures

`Sig f p` gives us full type safety and in-place traversal, yet writing
signatures like the one above across dozens of `std` functions feels a bit
clunky.

To drop `Ret`, we can use the difference-list trick, indexing `Sig` by both the
input function type `f` and the remaining type `r` after consuming its
parameters:

```haskell
infixr 2 :>

data Sig f r p where
    Param :: Proj a => p -> Maybe a -> Sig (a -> b) b p
    (:>)  :: Sig a b p -> Sig b c p -> Sig a c p

deriving instance Functor     (Sig f r)
deriving instance Foldable    (Sig f r)
deriving instance Traversable (Sig f r)
```

`Param` describes one parameter and `(:>)` chains them by unifying the
intermediate type:

```haskell
Param "s" Nothing                       :: Sig (Text -> r) r Name
Param "n" (Just 0)                      :: Sig (Int -> r) r Name
Param "s" Nothing :> Param "n" (Just 0) :: Sig (Text -> Int -> r) r Name
```

Pairing `f` with `Sig f r Name` pins down `r`, so `r` is always inferred.
Turning `Fn f` into a GADT lets `(:#)` capture the `Inj r` constraint that `Ret`
previously carried, keeping `r` hidden and leaving `Inj (Fn f)` unchanged:

```haskell
infix 1 :#

data Fn f where
    (:#) :: Inj r => f -> Sig f r Name -> Fn f

instance Inj (Fn f) where
    inj (f :# sig) = VFun (alignArgs sig >=> flip go f >=> pure . inj)
      where
        go :: Sig g s (Maybe Value) -> (g -> EvalM s)
        go (Param mVal mDef) = \g -> fmap g (resolveArg mVal mDef)
        go (s1 :> s2)        = go s1 >=> go s2
```

Each `Param` evaluates to a `g -> EvalM s` step, so `go` maps signature
composition `(:>)` straight onto Kleisli composition `(>=>)`.

With `(:#)` and `(:>)` in place, two small helpers, `(?=)` for optional defaults
and an `IsString` instance for required parameters, give us a compact DSL for
adding Haskell functions to the interpreter and `std` library while keeping
their _signature_ easy to read (and safe):

```haskell
infix 3 ?=

(?=) :: Proj a => Name -> a -> Sig (a -> b) b Name
n ?= def = Param n (Just def)

instance (f ~ (a -> r), p ~ Name, Proj a) => IsString (Sig f r p) where
    fromString n = Param (T.pack n) Nothing
```

Because `(:#)` binds looser than `(:>)` and `(?=)`, no extra parentheses are
needed around the signature. `padLeft` now reads directly like its Jsonnet
counterpart:

```haskell
-- Jsonnet: padLeft(str, len, ch=' ')
padLeft :# "str" :> "len" :> "ch" ?= ' '
```

Only much faster.

#### Monadic functions, revisited

One last wrinkle: replacing `Inj (a -> b)` with `Inj (Fn f)` leaves our
overlapping `Inj (a -> EvalM b)` instance behind---and thinking about it, we
never really needed it. We do have a value for suspended computations, `VThunk`,
which we can also use to lift errors into values:

```haskell
instance Inj a => Inj (EvalM a) where
    inj = VThunk . fmap inj
```

To avoid returning thunks, we just force the return value in `Inj (Fn f)`
(`Value.forceWHNF` is a no-op on values already in WHNF):

```haskell {hl_lines=[2]}
instance Inj (Fn f) where
    inj (f :# sig) = VFun (alignArgs sig >=> flip go f >=> Value.forceWHNF . inj)
```

Pure and monadic builtins for our native `std` now sit side by side:

```haskell
builtins :: Object
builtins = Object.fromList
    [ "codepoint" ~> ord         :# "str"
    , "sin"       ~> sin @Double :# "x"
    , "parseJson" ~> parseJson   :# "str"
    , "makeArray" ~> makeArray   :# "sz" :> "func"
    -- ...
    ]
  where
    parseJson = JSON.throwDecodeStrict @JSON.Value @EvalM
    makeArray = V.generateM @EvalM @Value
```

### Non-primitive defaults

Primitive defaults like numbers or booleans pass straight to `(?=)`, but
defaults in `std` can also be functions or `error` expressions. `std.minArray`
uses both:

```jsonnet
{
  local id = function(x) x,

  minArray(
    arr,
    keyF=id,
    onEmpty=error 'Expected at least one element in array. Got none'
  )::
  // ...
}
```

`minArray` returns the smallest element of `arr` ordered by `keyF`, or returns
`onEmpty` when `arr` is empty:

```haskell
minArray :: [Value] -> (Value -> EvalM Value) -> Value -> EvalM Value
minArray []       _    onEmpty = pure onEmpty
minArray (x : xs) keyF _       = foldM go x xs
  where
    go a b = do
        ka <- keyF a
        kb <- keyF b
        c  <- Value.compare ka kb
        pure $ if c == GT then b else a
```

where `Value.compare :: Value -> Value -> EvalM Ordering` is a monadic
comparator that throws on non-comparable value types.

Because `proj @Value` is just `pure`, a caller's `onEmpty` passes through
unforced unless `arr` is empty (where `Value.forceWHNF . inj` forces the
returned value). Both defaults now plug straight into the signature:

- **`keyF` defaults to `pure`** in place of Jsonnet's `id` (via `Proj (a ->
  EvalM b)`---again, Jsonnet functions are fallible).
- **`onEmpty` defaults via `err`**. Since runtime errors are thrown in `EvalM`,
  we reuse `Inj (EvalM a)` to suspend `throwM` in a `VThunk`:

```haskell
err :: Text -> Value
err = inj @(EvalM Value) . throwM . RuntimeError
```

```haskell
"minArray" ~> minArray
    :# "arr"
    :> "keyF"    ?= pure
    :> "onEmpty" ?= err "Expected at least one element in array. Got none"
```

From the caller's perspective, this behaves identically to Jsonnet's
`std.minArray` across positional, named, and default arguments.

## Should we rewrite all of `std`?

Now that Haskell functions can perfectly mimic `std.jsonnet`, it is tempting to
rewrite everything in Haskell. In practice, not every method is worth porting,
and maintaining a full rewrite would be a huge burden just to keep feature
parity with upstream in future versions.

Fortunately, Jsonnet's object model lets us cherry-pick. Upstream `std.jsonnet`
is defined as a single _open-recursive_ object:

```jsonnet
{
  local std = self,

  foldl(func, arr, init)::
    local aux(func, arr, running, idx) =
      if idx >= std.length(arr) then
        running
      else
        aux(func, arr, func(running, arr[idx]), idx + 1) tailstrict;
    aux(func, arr, init, 0),

  flattenArrays(arrs)::
    std.foldl(function(a, b) a + b, arrs, []),

  // ...
}
```

Moving `foldl` to Haskell can give us a faster `flattenArrays` for free:
Jsonnet's `+` combines right-biased overrides with late-bound `self`, so
existing methods automatically pick up the overridden field:

```jsonnet
{ a: 1, b: self.a + 1 } + { a: 3 } // { a: 3, b: 4 }
```

In `haskell-jsonnet`, `Object` forms a `Monoid` under mixin composition (`<>`),
matching `+`. Building the standard library is then just `stdJsonnet <>
builtins`: we leave upstream `std.jsonnet` as-is and layer the required
primitives plus a selected subset of Haskell overrides on the right.

## Benchmarks

Circling back to the original motivation, `flattenArrays` gives us a simple test
case for measuring how much we can improve `std` methods through our new FFI.
Since, as we saw above, `flattenArrays` is defined in terms of `foldl`, we can
compare three cases with `tasty-bench`:

1. **Baseline:** both `foldl` and `flattenArrays` from `std.jsonnet`.
2. **Haskell `foldl`:** `foldl` overridden in `builtins`, with `flattenArrays`
   still coming from `std.jsonnet`.
3. **Haskell `flattenArrays`:** `flattenArrays` overridden directly in
   `builtins`.

```haskell
benchFlattenArrays :: Expr
benchFlattenArrays =
  [jsonnet|
    std.flattenArrays(
      std.makeArray(5000, function(i) [i, i + 1, i + 2, i + 3])
    )
  |]
```

For the second case, we override `foldl`:

```haskell {hl_lines=[7,13]}
builtins :: Object
builtins = Object.fromList
    [ "codepoint" ~> ord         :# "str"
    , "sin"       ~> sin @Double :# "x"
    , "parseJson" ~> parseJson   :# "str"
    , "makeArray" ~> makeArray   :# "sz" :> "func"
    , "foldl"     ~> foldl       :# "func" :> "arr" :> "init"
    -- ...
    ]
  where
    parseJson = JSON.throwDecodeStrict @JSON.Value @EvalM
    makeArray = V.generateM @EvalM @Value
    foldl     = flip . V.foldM' @EvalM @Value @Value
```

Even with `foldl` in Haskell, `std.jsonnet`'s `flattenArrays` still runs
`function(a, b) a + b`, copying the growing accumulator at every step, making
allocations quadratic in the number of sub-arrays. For the third case, we can
avoid that naive implementation by reusing `Data.Vector.concat`, which does
linear concatenation. With our `Vector` instances, overriding `flattenArrays`
directly takes a single line:

```haskell
"flattenArrays" ~> V.concat @Value :# "arrs"
```

| Version | Time | Allocated | Copied | Peak memory |
| :--- | :--- | ---: | ---: | ---: |
| `std.jsonnet` | `478 ms ± 22 ms` | `534 MB` | `20 MB` | `737 MB` |
| `foldl` | `109 ms ± 9.9 ms` | `524 MB` | `9.2 MB` | `25 MB` |
| `flattenArrays` | `30.3 ms ± 1.7 ms` | `143 MB` | `7.2 MB` | `19 MB` |

Moving just `foldl` to Haskell makes `flattenArrays` about 4x faster and drops
peak memory from `737 MB` to `25 MB`. The repeated `a + b` calls in
`std.jsonnet` still do the same quadratic copies underneath. Replacing
`flattenArrays` with `V.concat` cuts allocations down to `143 MB` and runtime to
`30.3 ms` (~16x faster than the baseline).

Even on a single function, these numbers show that the detour to move `std`
methods from Jsonnet into Haskell is well worth it.

## Alternative designs

Before settling on a GADT encoding, I considered several other common
approaches. An `Applicative` parser à la `optparse-applicative` can handle named
and optional arguments too:

```haskell
padLeft <$> req "str" <*> req "len" <*> opt "ch" ' ' :: ArgParser Text
```

Applying `padLeft` through `<$>` and `<*>` bakes the function into the parser,
erasing its curried type behind `ArgParser Text` and introducing parser
combinators where we just need a fancy parameter list.

Another option is attaching names and defaults to argument types with
`DataKinds`, in the style of `servant`:

```haskell
padLeft :: Arg "str" Text -> Arg "len" Int -> Opt "ch" ' ' Char -> Text
```

This pushes the FFI into the function type, so functions from `text` or `vector`
cannot be reused as directly as we've shown, adding boilerplate. Type-level
defaults beyond simple literals become impractical, too.

## Conclusion

Injection-projection pairs bridge dynamic `Value`s and Haskell types, while the
type-indexed GADT augments plain Haskell functions with parameter names and
defaults. Together, they give us a scalable, easy-to-use FFI to selectively add
fast, native versions of common `std` methods without compromising on type
safety or compatibility with upstream `std.jsonnet`. Because standard libraries
tend to expose very similar APIs, packages like `text` and `vector` often
provide near drop-in replacements, as we've seen throughout the post.
