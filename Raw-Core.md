## Appearance

The Raw Core IR shows a fairly close representation of the parsed Syntax, without any kind of shape that is appropriate for internal transformations.

```haskell
-- In boreal
module Stdlib.Prelude where

type Bool = True | False
```

```haskell
-- Internal representation in Raw Core
Module
    { moduleName = "Stdlib.Prelude"
    , topLevelDeclarations =
        [ TypeDeclaration "Bool"
            [ "True"
            , "False"
            ]
        ]
    }
```

## Invariants

* Every binding has a unique name