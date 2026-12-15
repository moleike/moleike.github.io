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

Six or seven years ago, I started writing [haskell-jsonnet][haskell-jsonnet], a
Jsonnet interpreter in Haskell. Jsonnet is a hermetic, sandboxed data-templating
language and JSON superset used for generating large configuration from modular
templates. It is untyped and lazy, with first-class functions, open recursion,
and a semi-formal [specification][spec]—includes an evaluation semantics.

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
manipulation and data marshalling methods like `std.manifestYamlDoc` would
benefit from reusing the Haskell ecosystem. Moving toward a mostly native std
meant building a proper FFI between Haskell and Jsonnet.

[spec]: https://jsonnet.org/ref/spec.html
[haskell-jsonnet]: https://github.com/moleike/haskell-jsonnet

```jsonnet
local padLeft(str, len, ch=' ') =
  local aux(w, acc) =
    if w <= 0 then acc else aux(w - 1, ch + acc);
  aux(len - std.length(str), str);
```

```haskell
import Data.Text qualified as T

padLeft :: Text -> Int -> Char -> Text
padLeft s n c = T.justifyRight n c s
```

We can see, however, the impedance mismatch between Jsonnet and Haskell in the
type of padLeft. Jsonnet supports both positional and named (keyword) arguments,
as well as default parameter values, similar to Python. Its values—a superset of
JSON—are also not as fine-grained as Haskell's, so a Char maps to a string of
length one, and an Int to an integral Double.

```haskell
instance (Proj a, Inj b) => Inj (a -> b) where
    inj f = mkFun $ \x -> do
        !a <- proj x
        pure (inj (f a))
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

