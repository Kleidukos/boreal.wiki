The pipeline is based on the methodology of micro-IRs

1. Tree-sitter produces an internal representation
1. Aforementioned representation is turned into a [[Syntax|Syntax-representation]] on the Haskell side
1. Semantic analysis happens
1. [[Syntax|Syntax-representation]] is transformed into a [[RawCore|Raw-Core]] representation (we lose information about original syntax)
1. [[RawCore|Raw-Core]] is transformed into a [[ANFCore|ANF-Core]] representation
1. [[ANFCore|ANF-Core]] is turned into [[Lua|Lua-Backend]]