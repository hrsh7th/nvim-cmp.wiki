```lua
local cmp = require("cmp")
```

`cmp.setup` overwrites the cmp settings globally. For temporary settings, `cmp.setup.buffer` is recommended. This only applies to that buffer.

Here is an example of disabling cmp when `&filetype = python`
```vim
au FileType python lua require("cmp").setup.buffer({completion={autocomplete=false}})
```