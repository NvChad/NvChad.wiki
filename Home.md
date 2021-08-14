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

(*nix systems only)

## Prerequisites

+ Install neovim 0.5+
+ A [Nerdfont](https://github.com/ryanoasis/nerd-fonts) on your terminal.

## Dependencies
+ `git`
+ `curl` (only for automatic installation)
+ Node.js

## Automatic Installation

```bash
curl -s https://raw.githubusercontent.com/siduck76/NvChad/main/install.sh > installer.sh && bash installer.sh --install && rm -rf installer.sh
```

This will install NvChad, and afterwards open NeoVim (press `Enter` or `y` to skip the errors, they will only appear once).

## Manual Installation

(Use only if the install script didn't work)

+ Install packer.nvim (the plugin manager)

```bash
git clone https://github.com/wbthomason/packer.nvim\
 ~/.local/share/nvim/site/pack/packer/start/packer.nvim
```

+ Clone this repository (`git clone https://github.com/siduck76/NvChad.git`)
- Copy the `lua` directory and the `init.lua` file to `$HOME/.config/nvim/`.
- Open NeoVim and press `Enter` to skip the errors for now and type `:PackerInstall`
- Install language servers and [prettier](https://github.com/prettier/prettier), this usually depends on the language support you want to add in your NeoVim config.

([For Windows](https://github.com/siduck76/NvChad/issues/93#issuecomment-870517850))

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

## Code Formating && Pretifying 

- NvChad uses neoformat , install the formatters for the language you want from [here](https://github.com/sbdchd/neoformat).
- for example : to format html , css and js I just need prettier to be installer and its done! 
<br><br>

## Syntax highlighting 

- nvim-treesitter usually adds the syntax highlighting based on the language, check the supported languages list [here](https://github.com/nvim-treesitter/nvim-treesitter#supported-languages)
- Add the language (name) in the ensure_installed section of the lua/treesitter-nvim.lua file 

## User Config 

check lua/chadrc.lua