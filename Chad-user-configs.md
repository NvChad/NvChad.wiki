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
2) Replace galaxyline’s packer configurations with lualine. Provided at the same config).

It’s advised to recompile packer:
 - rm -r -f nvim/plugin
 - PackerSync -> PackerCompile

 
Sample config: [lualine.lua (with packer config)](https://pastebin.com/GAqjd1YU)<br>
Onedark theme sample images:

With lsp attached `Normal Mode`.
![with lsp attached](https://i.ibb.co/qykJfDF/screenshot-2021-08-02-15-39-57.png)
With lsp detached `Visual Mode`.
![without lsp attached](https://i.ibb.co/6y77Mx9/screenshot-2021-08-02-15-48-17.png)

## zsh-completion ( compe )

[Edit pluginlist.lua and compe.lua](https://github.com/siduck76/NvChad/pull/209/files)

## Tmux integration in Vim buffers ( now in lua! )
['aserowy/tmux.nvim'](https://github.com/aserowy/tmux.nvim) - check out the repo for more info.<br>
**Requirements:** nvim >= 0.5, tmux >= 3.2 <br>
**What does it do:**<br>
Allows seamless movement between tmux/vim windows and panes, resizing them with simple vim keybindings (C-hjkl for movement and A-hjkl for resizing). <br>

**How to set up:** <br>
Create a tmux.lua in plugins folder.

```lua
-- Configuration for tmux integration
local present, tmux = pcall(require, "tmux")
if not present then
    return
end

tmux.setup({
    copy_sync = {
        enable = false, -- since clipboard is set to unnamed already
    },
    navigation = {
        enable_default_keybindings = true, -- enables c-hjkl for navigation
    },
    resize = {
        enable_default_keybindings = true, -- enables alt/option-hjkl for resizing 
    }
})
```
In plugList.lua add the following:

```lua
use {
    "aserowy/tmux.nvim",
    config = function()
      require "plugins.tmux"
    end
} 
```   

In mappings.lua add the following:
```lua
map("n", "C-h", [[<Cmd>lua require("tmux").move_left()<CR>]], opt)
map("n", "C-j", [[<Cmd>lua require("tmux").move_bottom()<CR>]], opt)
map("n", "C-k", [[<Cmd>lua require("tmux").move_top()<CR>]], opt)
map("n", "C-l", [[<Cmd>lua require("tmux").move_right()<CR>]], opt)

map("n", "M-h", [[<Cmd>lua require("tmux").resize_left()<CR>]], opt)
map("n", "M-j", [[<Cmd>lua require("tmux").resize_bottom()<CR>]], opt)
map("n", "M-k", [[<Cmd>lua require("tmux").resize_top()<CR>]], opt)
map("n", "M-l", [[<Cmd>lua require("tmux").resize_right()<CR>]], opt)
```
In your .tmux.conf add the following:
```yaml
is_vim="ps -o state= -o comm= -t '#{pane_tty}' | grep -iqE '^[^TXZ ]+ +(\\S+\\/)?g?(view|n?vim?x?)(diff)?$'"

bind-key -n 'C-h' if-shell "$is_vim" 'send-keys C-h' 'select-pane -L'
bind-key -n 'C-j' if-shell "$is_vim" 'send-keys C-j' 'select-pane -D'
bind-key -n 'C-k' if-shell "$is_vim" 'send-keys C-k' 'select-pane -U'
bind-key -n 'C-l' if-shell "$is_vim" 'send-keys C-l' 'select-pane -R'

bind-key -T copy-mode-vi 'C-h' select-pane -L
bind-key -T copy-mode-vi 'C-j' select-pane -D
bind-key -T copy-mode-vi 'C-k' select-pane -U
bind-key -T copy-mode-vi 'C-l' select-pane -R

bind -n 'M-h' if-shell "$is_vim" 'send-keys M-h' 'resize-pane -L 1'
bind -n 'M-j' if-shell "$is_vim" 'send-keys M-j' 'resize-pane -D 1'
bind -n 'M-k' if-shell "$is_vim" 'send-keys M-k' 'resize-pane -U 1'
bind -n 'M-l' if-shell "$is_vim" 'send-keys M-l' 'resize-pane -R 1'

bind-key -T copy-mode-vi M-h resize-pane -L 1
bind-key -T copy-mode-vi M-j resize-pane -D 1
bind-key -T copy-mode-vi M-k resize-pane -U 1
bind-key -T copy-mode-vi M-l resize-pane -R 1

```