This page is meant to have all specific user configs which arent included in NvChad's config but might be useful to some. Similar to [suckless](https://suckless.org/) where the user only has a bare bones program (i.e NvChad which can be considered as a base config since it has a set of very useful plugins installed by default only) and the user has to adds patches for the features he wants. But in Our case we will have many useful chad mini configs ( regarding some feature ) added here so the user adds the config only he wants , thus maintaining his NvChad config minimal and suckless , less bloated :)

## Emmet-ls lspconfig ( add in lspconfig.lua)

```
local nvim_lsp = require "lspconfig"
local configs = require "lspconfig/configs"

configs.emmet_ls = {
    default_config = {
        cmd = {"emmet-ls", "--stdio"},
        filetypes = {"html", "css"},
        root_dir = function()
            return vim.loop.cwd()
        end,
        settings = {}
    }
}

nvim_lsp.emmet_ls.setup {
    on_attach = on_attach
}
```

## Rainbow parenthesis  

(pluginlist.lua file)

```
use {"p00f/nvim-ts-rainbow", event = "BufRead"} run :PackerSync

( treesitter config , ts_config.setup section**)

rainbow = {
     enable = true,
     extended_mode = true,
     max_file_lines = 1000
 }
```
check [nvim-ts-rainbow](https://github.com/p00f/nvim-ts-rainbow) for better config