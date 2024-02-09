## Appearance

The Raw Core IR shows a fairly close representation of the parsed Syntax, without any kind of shape that is appropriate for internal transformations.

```haskell
-- Boreal
module Mod where

main = 42 + 1 + 1 - 1

```

```haskell
-- Internal representation in Raw Core
    { moduleName = "Mod"
    , topLevelDeclarations =
        [ Fun "main" []
            ( Call "+"
                [ Call "+"
                    [ Literal 42
                    , Literal 1
                    ]
                , Call "-"
                    [ Literal 1
                    , Literal 1
                    ]
                ]
            )
        ]
    }
```

## Invariants

* Every binding has a unique name