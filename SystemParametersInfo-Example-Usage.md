SystemParametersInfo is located in user32.go and has many uses.

# Arguments

SystemParametersInfo takes four arguments:

```
uiAction uint32
uiParam  uint32
pvParam  unsafe.Pointer
fWinIni  uint32
```

`uiAction` dictates what action SystemParametersInfo will take. Some uiActions use the `uiParam` argument. If the specific `uiAction` you are using does not use `uiParam`, pass `uiParam` as 0. The `fWinIni` argument is used to send or update the Windows ini file after performing the `uiAction`.

## pvParam

`pvParam`