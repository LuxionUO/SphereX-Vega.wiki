# Functions
In Vega, there are many functions that allow you to play around to get or read data.

| Command | Type | Description | Example |
| ------- | ---- | ----------- | ------- |
| `.vega` or `.v` | Execute | Open the Vega panel | |
| `.vedit` | Execute | Open the new Edit menu | |
| `.vinfo` | Execute | Open the new Info menu | |
| `AccountIsOnline` | Read Only | Returns 1 if one of the characters in the account is playing | `<AccountIsOnline <Ref1.Account>>` return 0 or 1 |
| `Commas` | Read Only | Print numbers comma-separated. | `<Commas <Ref1.Gold>>` transform `198374` in `198,374` |
| `vGetAccountBalance` | Read Only | Return the sum of all gold in the account, for all characters | `<Ref1.vGetAccountBalance>`, to add commas use `<Comma <Ref1.vGetAccountBalance>>` |