`VegaDiv` is a shortcut function to call a header cell in Vega Dialog, you can use it to define a certain area to be a table header.

| How to use it |
| ---- |
| `VegaDiv <x>,<y>,<width>,<height>,<text>,<color>` | 

### Example

| Code | Output |
| ---- | ------ |
| `VegaDiv 10,10,350,20,Information,50` | ![](https://i.gyazo.com/d2eab0308cde0fa7feff5246b73bd26b.png) |

If you need to recall `local` variables already set up in the dialog you **must** use `call`

### Example
```
call VegaDiv 10,10,350,20,<local.SkillName>,50
```