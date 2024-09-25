# Functions
## Built-in Functions
These are documented [here](https://create.roblox.com/docs/reference/engine/libraries/math)
## V1 Functions
### avg(... : number)
returns the average between $n$ inputs
```lua
-- Assuming that the module is located in ServerStorage
local Math = require(game.ServerStorage.Math_Plus)
print(Math.avg(1, 2, 3, 4, 5)) -- 3
```
### cbrt(x:number)
returns the cube root of $x$
Note: This function has a small margin of error due to floating points. The problem has been fixed on integers but not on decimals.