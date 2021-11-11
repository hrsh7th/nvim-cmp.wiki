# Basic Customisations

You can display the fancy icons to completion-menu with [lspkind-nvim](https://github.com/onsails/lspkind-nvim).

Install the plugin and put this snippet on your config.

```lua
local cmp = require('cmp')
local lspkind = require('lspkind')
cmp.setup {
  formatting = {
    format = lspkind.cmp_format(),
  },
}
```

You can optionally append `with_text = true` into `lspkind.cmp_format()` to show the name of item kinds.

To display the source of the completion items, add `menu` and put the source names in the table.

```diff
formatting = {
  format = lspkind.cmp_format({
    with_text = true,
+   menu = ({
+     buffer = "[Buffer]",
+     nvim_lsp = "[LSP]",
+     luasnip = "[LuaSnip]",
+     nvim_lua = "[Lua]",
+     latex_symbols = "[Latex]",
+   })
  }),
},
```

Alternatively, you can also do the above without having to install an extra plugin.

Define icons on your own

```lua
local kind_icons = {
  Text = "",
  Method = "",
  Function = "",
  Constructor = "",
  Field = "",
  Variable = "",
  Class = "ﴯ",
  Interface = "",
  Module = "",
  Property = "ﰠ",
  Unit = "",
  Value = "",
  Enum = "",
  Keyword = "",
  Snippet = "",
  Color = "",
  File = "",
  Reference = "",
  Folder = "",
  EnumMember = "",
  Constant = "",
  Struct = "",
  Event = "",
  Operator = "",
  TypeParameter = ""
}
```
Setup

```lua
local cmp = require('cmp')
cmp.setup {
  formatting = {
    format = function(entry, vim_item)
      -- Kind icons
      vim_item.kind = string.format('%s %s', kind_icons[vim_item.kind], vim_item.kind) -- This concatonates the icons with the name of the item kind
      -- Source
      vim_item.menu = ({
        buffer = "[Buffer]",
        nvim_lsp = "[LSP]",
        luasnip = "[LuaSnip]",
        nvim_lua = "[Lua]",
        latex_symbols = "[LaTeX]",
      })[entry.source.name]
      return vim_item
    end
  },
}
```