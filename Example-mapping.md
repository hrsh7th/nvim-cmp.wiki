You can use the following examples.

## Super-Tab like mapping

### vim-vsnip

```lua
local cmp = require('cmp')
cmp.setup {
  ... Your other configuration ...
  mapping = {
    ['<Tab>'] = cmp.mapping(function()
    end, { 'i', 's' }),
    ['<S-Tab>'] = cmp.mapping(function()
    end, { 'i', 's' }),
  }
  ... Your other configuration ...
}
```

### luasnip

```lua
```