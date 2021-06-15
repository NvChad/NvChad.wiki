Welcome to the NvChad wiki!

# Config structure

```
     nvim
      ├──init.lua
      └──lua
          └──anything.lua
```

- The init.lua is used instead of init.vim.
- The lua folder contains modules ( config files ) , in the example above anything.lua file in lua folder could be considered as a module.
- The anything.lua file is supposed to have any neovim config written in lua , its like splitting the overall config into small bits and make it more organized , like one module for highlights and colors , another one for statusline and so on!.
- To load or source that "anything" module (like making it load with init.lua ) ,add this is in init.lua : require "anything".
<br><br>

# Clone my setup 

- Install neovim-nightly , also use a nerdfont on your terminal.
- Use these [colors](https://github.com/siduck76/dotfiles/blob/master/thinkpad/.Xresources) for your terminal , Its in xresources format so it'd would be easier to use a terminal that supports xresources like st , urxvt , xterm , My [st build](https://github.com/siduck76/st).
- If you're unable to change to onedark colorscheme for your terminal then just set your termina's bg color to #1e222a.
- The install.sh script will delete old neovim config so backup!!
- run the install.sh file (this might work only on nix systems) , this opens neovim (press enter or y to skip the errors , the errors will only show once).

-   Manual installation   , incase the install.sh doesnt work for you :

###   Install packer.nvim 

```
git clone https://github.com/wbthomason/packer.nvim\
 ~/.local/share/nvim/site/pack/packer/start/packer.nvim
```

- copy lua folder and init.lua into ~/.config/nvim.
- Open neovim and press enter to skip the error for now and type :PackerInstall 
- Install language servers and prettier ( for autocompletion etc and code formatting , nodejs should be installed too!) , this usually 
  depends on the language support you want to add in your neovim config.

### - Install  Lsp Servers  


 - install the languages you want , check [nvim-LspInstall](https://github.com/kabouzeid/nvim-lspinstall)
 ```
   example  - :LspInstall html
```

- To setup any language server ( which isnt supported by nvim-LspInstall) follow this guide https://github.com/neovim/nvim- 
  lspconfig/blob/master/CONFIG.md
<br><br>

```
-- Emmet-ls lspconfig ( put this at last in nvim-lspconfig.lua file)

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
## - Code Formating && Pretifying 

- NvChad uses neoformat , install the formatters for the language you want from [here](https://github.com/sbdchd/neoformat).
- for example : to format html , css and js I just need prettier to be installer and its done! 
<br><br>

## Syntax highlighting 

- nvim-treesitter usually adds the syntax highlighting based on the language, check the supported languages list [here](https://github.com/nvim-treesitter/nvim-treesitter#supported-languages)
- Add the language (name) in the ensure_installed section of the lua/treesitter-nvim.lua file 

##  Guides to migrate your nvim configs to init.lua  

Give these a quick read if you want to learn basic lua configuring in neovim 
- [learn lua](https://learnxinyminutes.com/docs/lua/)
- https://github.com/nanotee/nvim-lua-guide
- https://alpha2phi.medium.com/neovim-init-lua-e80f4f136030
- https://oroques.dev/notes/neovim-init/
- https://icyphox.sh/blog/nvim-lua/
 