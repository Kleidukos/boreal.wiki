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
local StdlibziPrelude = dofile("./Stdlib/Prelude.lua")
local function main()
  local prim_add0 = 42 + 1
  local prim_sub1 = 1 - 1
  return prim_add0 + prim_sub1
end
local Mod = {main = main}
return Mod
```

As you can see, the prelude is automatically imported.

---

Case expressions:

```haskell
module Module where

type Colour 
  = Red
  | Green
  | Blue

showcolour colour = 
  case colour of
    | Red -> "red"
    | Green -> "green"
    | Blue -> "blue"
```

```lua
-- Module
local StdlibziPrelude = dofile("./Stdlib/Prelude.lua")
local Colour = { Red = {}, Green = {}, Blue = {} }
local function showcolour(colour)
	local table0 = { [Red] = "red", [Green] = "green", [Blue] = "blue" }
	return table0[colour]
end
local Module = { showcolour = showcolour, Colour = Colour }
return Module
```