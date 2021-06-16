## Emmet-ls lspconfig (lspconfig.lua)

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