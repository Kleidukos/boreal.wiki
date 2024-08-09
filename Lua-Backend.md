## Appearance

For the following code:

```haskell
-- Boreal
module Mod where

main = 42 + 1 + 1 - 1
```

We get this representation

```lua
-- Mod
local StdlibziPrelude = dofile("/home/hecate/Projects/boreal/testsuite/../_build/libs/Stdlib/Prelude.lua")
local function main()
  local prim_add0 = 42 + 1
  local prim_sub1 = 1 - 1
  return prim_add0 + prim_sub1
end
local Mod = {main = main}
return Mod
```

As you can see, the prelude is automatically imported