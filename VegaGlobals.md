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

## All Available Elements

| Element | Description |
| ------- | ----------- |
| [[VegaDiv]] x,y,width,height,text,color | Place a header cell with a text inside. |
| [[VegaDivEmpty]] x,y,width,height | Place a header cell without any content. |
| [[VegaDivSub]] x,y,width,height,text,color | Place a secondary cell with a text inside. |
| [[VegaDivSubEmpty]] x,y,width,height,text,color | Place a secondary cell without any content. |
| [[VegaDivSubTrunc]] x,y,width,height,text,color | Place a secondary cell with a truncate text that fit perfectly in the cell sizes. |
| [[VegaBtn]] x,y,type,text,ButtonID | Place a button with a text next to him |
| [[VegaBtnEmpty]] x,y,type,ButtonID | Place a button |
| [[VegaTextarea]] x,y,width,height,color,textID,limit,pretext | Place a Textentry with limited test, set limit to 0 for unlimited text |