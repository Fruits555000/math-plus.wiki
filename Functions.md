# Functions
## Built-in Functions
These are documented [here](https://create.roblox.com/docs/reference/engine/libraries/math)
## V1 Functions
### avg(...: number)
* returns the average between $n$ inputs
```lua
-- Assuming that the module is located in ServerStorage
local Math = require(game.ServerStorage.Math_Plus)
print(Math.avg(1, 2, 3, 4, 5)) -- 3
```
### cbrt(x: number)
* returns the cube root of $x$ 
```lua
-- Assuming that the module is located in ServerStorage
local Math = require(game.ServerStorage.Math_Plus)
print(Math.cbrt(64)) -- 4
```
### fact(x: number)
* returns the factorial of $x$
```lua
-- Assuming that the module is located in ServerStorage
local Math = require(game.ServerStorage.Math_Plus)
print(Math.fact(5)) -- 120
```
### factorsof(x: number): {number}
* returns a table of the factors of $x$
```lua
-- Assuming that the module is located in ServerStorage
local Math = require(game.ServerStorage.Math_Plus)
print(Math.factorsof(72)) -- {1, 2, 3, 4, 6, 8, 9, 12, 18, 24, 36, 72}
```
### sum(min: number, max: number, formula: (number) -> number?)
* returns $`\sum_{i = max}^{min} formula`$ with formula being an optional paramater