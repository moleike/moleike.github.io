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

6 years ago, I started writing [haskell-jsonnet][haskell-jsonnet], a
[Jsonnet][jsonnet] interpreter in Haskell. Jsonnet is a data-templating language
built as a superset of JSON. It is untyped, has first-class functions, and pairs
object composition and open recursion with call-by-need evaluation, which scales
nicely when generating large configurations. Unlike traditional scripting
languages, it enforces purity and restricts I/O, ensuring configuration builds
are reproducible. These and other features are detailed in a _semi_-formal
[specification][spec]—including an evaluation semantics.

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

To motivate a bit what we are trying to do, suppose we have a function,
`padLeft`, that we use for generating uniform identifiers:

```jsonnet
local padLeft(str, len, ch=' ') =
  local aux(w, acc) =
    if w <= 0 then acc else aux(w - 1, ch + acc);
  aux(len - std.length(str), str);
```

After profiling, we see an opportunity for a native version:

```haskell
import Data.Text qualified as T

padLeft :: Text -> Int -> Char -> Text
padLeft s n c = T.justifyRight n c s
```

In Jsonnet, we can register native extensions via `std.native`:

```jsonnet
local padLeft = std.native('padLeft')

local nodeName = 'worker-%s' % padLeft(std.toString(i + 1), 3, '0');
// generates worker-001, etc.
```

We can see, however, the impedance mismatch between Jsonnet and Haskell in the
type of `padLeft`. Haskell functions are curried whereas Jsonnet functions are
uncurried and support both positional and named (keyword) arguments, as well as
default parameter values, similar to Python. Its values—a superset of JSON—are
also not as fine-grained as Haskell's, so a `Char` should somehow map to a
string of length one, and an `Int` to an integral `Double`.

To bridge Haskell and Jsonnet values, we can start with the interpreter's core
`Value` representation. Alongside Jsonnet's JSON-like primitives and AST
(`Core`) closures (`VClos`), we add a constructor for native Haskell functions:

```haskell {hl_lines=[9]}
data Value
    = VNull
    | VBool Bool
    | VNum Double
    | VStr Text
    | VObj Object Cache
    | VArr (Vector Value)
    | VClos Env [(Name, Maybe Core)] Core
    | VFun (Value -> Value)
```

Notice what `VClos` carries: parameter names paired with optional default
expressions. For a first attempt at native functions, though, let's see how far
a plain unary `VFun (Value -> Value)` takes us.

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
 - `proj :: Value -> EvalM a` is monadic and fallible (Jsonnet is lazy and
   dynamically typed, so `proj` must call `forceWHNF` and throws a
   `TypeMismatch` on the wrong constructor).
   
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

```haskell
builtins :: Object
builtins =
    [ "codepoint" ~> ord
    , "char" ~> chr
    , "sin" ~> sin @Double
    , "reverse" ~> V.reverse @Value
    , "encodeUTF8" ~> B.unpack . T.encodeUtf8
    , "decodeUTF8" ~> T.decodeUtf8 . B.pack
    , "parseJson" ~> JSON.throwDecodeStrict @JSON.Value @EvalM
    ]
```


```haskell
-- Section 4 (before unifying VClos and VFun):
instance (Inj a, Proj b) => Proj (a -> EvalM b) where
    proj v = do
        v' <- Value.forceWHNF v
        case v' of
            VFun f       -> pure (\x -> f (inj x) >>= proj)
            clos@VClos{} -> pure (\x -> evalClos clos [Pos (inj x)] >>= proj)
            _            -> throwE (TypeError "function" v')
```

