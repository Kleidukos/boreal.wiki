The pipeline is based on the methodology of micro-IRs

1. Tree-sitter produces an internal representation
1. Aforementioned representation is turned into a `Syntax` on the Haskell side
1. Semantic analysis happens
1. `Syntax` is transformed into a [`RawCore`](https://github.com/Kleidukos/boreal/wiki/Raw-Core) representation (we lose information about original syntax)
1. `RawCore` is transformed into a `ANFCore` representation
1. Liveness analysis where ANFCore is enriched with liveness annotations for all the bindings
1. `ANFCore` is turned into `ASM`
1. `ASM` is printed out as assembly on disk