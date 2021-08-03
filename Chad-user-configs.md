This page is meant to have all specific user configs which arent included in NvChad's config but might be useful to some. A Little Similar to [suckless](https://suckless.org/) where the user only has a bare bones program (i.e NvChad which can be considered as a base config since it has a set of very useful plugins installed by default only) and the user has to adds patches for the features he wants. But in Our case we will have many useful chad mini configs ( regarding some feature ) added here so the user adds the config only he wants , thus maintaining his NvChad config minimal and less bloated as possible.

## Emmet-ls lspconfig ( add in lspconfig.lua)

```lua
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

```lua
use {"p00f/nvim-ts-rainbow", event = "BufRead"} run :PackerSync

( treesitter config , ts_config.setup section**)

rainbow = {
     enable = true,
     extended_mode = true,
     max_file_lines = 1000
 }
```


check [nvim-ts-rainbow](https://github.com/p00f/nvim-ts-rainbow) for better config

## Java LSP Jdtls (bare bones) configuration

With recent [lspconfig PR](https://github.com/neovim/nvim-lspconfig/commit/d2e6bd6a8b9ce6c36e44062c8eddc24ca2eb12ab) installing JDTLS was simplified with lspconfig. 

Steps to install in NvChad.
1) Confirm you have Java installed on your machine with `java --version`. Otherwise install Java with your package manager. <br>
2) Install `jdtls` with `:LspInstall java`. This will install the jdtls to your cache folder at `nvim/lspinstall/` <br>
3) Set an environment variable in your shell rc file (bashrc/zshrc etc).<br>
example using XDG standards & zsh: <br>

```bash 
echo export JDTLS_HOME="$XDG_DATA_HOME/nvim/lspinstall/java >> $ZDOTDIR/.zshrc"
```
> If you don't use XDG standards replace $XDG_DATA_HOME with $HOME/.cache.<br>
> If your `.zshrc` file is at the home directory replace $ZDOTDIR with $HOME. <br>

4) Confirm installation was successful by entering a java buffer. <br>

This provides minimal jdtls functionality. To extract the most out of this language server check out [nvim-jdtls](https://github.com/mfussenegger/nvim-jdtls).

## Lualine (galaxyline alternative)
[hoob3rt/lualine.nvim](https://github.com/hoob3rt/lualine.nvim) - check out the repository for more info.<br>
Setup instructions:
1) Create lualine.lua under plugins directory and paste the configurations below.
2) Replace galaxyline contents from 
Sample config: [lualine.lua (with packer config)](https://pastebin.com/GAqjd1YU)<br>
Onedark theme sample images:

With lsp attached `Normal Mode`.
![with lsp attached](https://i.ibb.co/qykJfDF/screenshot-2021-08-02-15-39-57.png)
With lsp detached `Visual Mode`.
![without lsp attached](https://i.ibb.co/6y77Mx9/screenshot-2021-08-02-15-48-17.png)

## zsh-completion ( compe )

[Edit pluginlist.lua and compe.lua](https://github.com/siduck76/NvChad/pull/209/files)
