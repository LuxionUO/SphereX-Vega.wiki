Vega supports a new Dialog logic to create shortcut that allow you to create a pretty tables.

### Traditional system
```php
local.X = 10
local.Y = 10
local.Width = 200
local.Height = 20
local.String = "Text Example"
local.FontColor = 0
local.Border = 1

GumpPicTiled <local.X> <local.Y> <local.Width> <local.Border> 2702
GumpPicTiled <local.X> <local.Y> <local.Border> <local.Height> 2702
GumpPicTiled <eval <local.Width>+<local.X>> <Eval <local.Y>+1> <local.Border> <local.Height> 2702
GumpPicTiled <local.X> <eval <local.Height>+<local.Y>> <local.Width> <local.Border> 2702
GumpPicTiled <Eval <local.X>+<local.Border>> <Eval <local.Y>+<local.Border>> <Eval <local.Width>-1> <Eval <local.Height>-1> 3004
DText <Eval <local.X>+4> <Eval <local.Y>+2> <local.FontColor> <local.String>
```

### Vega Shortcut
With Vega shortcut library we can translate all the code above with just one line.
```php
VegaDiv 10,10,200,20,Text Example,0
```
And the result will be the same.