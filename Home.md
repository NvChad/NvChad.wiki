Welcome to the NvChad wiki!

NOTE : THIS IS GOING TO MOVE TO A DOCS SITE SO WATCHOUT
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

(*nix systems only)

## Prerequisites

+ Install neovim 0.5+
+ A [Nerdfont](https://github.com/ryanoasis/nerd-fonts) on your terminal.

## Dependencies
+ `git`
+ Node.js

## Automatic Installation

```
git clone git@github.com:NvChad/NvChad.git ~/.config/nvim --depth 10 && nvim +PackerSync
```
 
([For Windows](https://github.com/siduck76/NvChad/issues/93#issuecomment-870517850))


### Uninstall 

```
rm -rf ~/.local/share/nvim && ~/.config/nvim
```

### Install  Lsp Servers  

 - install the languages you want , check [nvim-LspInstall](https://github.com/kabouzeid/nvim-lspinstall)<br>
```vim
:LspInstall html
```

- To setup any language server ( which isnt supported by nvim-LspInstall) follow this guide https://github.com/neovim/nvim- 
  lspconfig/blob/master/CONFIG.md
<br><br>

## Dashboard

- Dashboard is hidden by default i.e it wont show on the startup screen unless you call it via its mapping ( space + d + b ) , anyways you can enable it , [check](https://github.com/siduck76/NvChad/issues/100#issuecomment-869091317)

## Code Formating 

- NvChad uses neoformat , install the formatters for the language you want from [here](https://github.com/sbdchd/neoformat).
- for example : to format html , css and js I just need prettier to be installer and its done! 
<br><br>

## Syntax highlighting 

- nvim-treesitter usually adds the syntax highlighting based on the language, check the supported languages list [here](https://github.com/nvim-treesitter/nvim-treesitter#supported-languages)
- Add the language (name) in the ensure_installed section of the lua/treesitter-nvim.lua file 

## User Config 

check lua/chadrc.lua