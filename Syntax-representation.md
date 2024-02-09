## Appearance

For the following code:

```haskell
-- Boreal
module Mod where

main = 42 + 1 + 1 - 1
```

We get this representation:

```haskell
BorealNode "source"
    [ BorealNode "module_declaration"
        [ BorealAtom "module"
        , BorealIdent "Mod"
        , BorealAtom "where"
        ]
    , BorealNode "top_level_declarations"
        [ BorealNode "function_declaration"
            [ BorealIdent "main"
            , BorealNode "arguments" []
            , BorealAtom "="
            , BorealNode "function_body"
                [ BorealNode "simple_expression"
                    [ BorealNode "+"
                        [ BorealNode "simple_expression"
                            [ BorealNode "+"
                                [ BorealNode "simple_expression"
                                    [ BorealAtom "42" ]
                                , BorealNode "simple_expression"
                                    [ BorealAtom "1" ]
                                ]
                            ]
                        , BorealNode "simple_expression"
                            [ BorealNode "-"
                                [ BorealNode "simple_expression"
                                    [ BorealAtom "1" ]
                                , BorealNode "simple_expression"
                                    [ BorealAtom "1" ]
                                ]
                            ]
                        ]
                    ]
                ]
            ]
        ]
    ]
```