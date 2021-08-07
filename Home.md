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
+ [Optionally] a [Nerdfont](https://github.com/ryanoasis/nerd-fonts) on your terminal.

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
:LspInstall html " example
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

## Autosave 

In options.lua

```lua
g.auto_save = true 
```

## Themes
- NvChad comes with multiple themes. 
- The lua/themes folder contains the theme files , each theme file has a table ( lua table ) containing some hex colors.
- Theme can be set in the init.lua file.
- Default theme is onedark.  
- use space + t + h to switch themes!

# Submitting your own themes 

- NvChad is depended on 3 things for the themes : 

1. The base16 plugin's colorschemes for syntax highlighting only
2. The theme files in lua/themes folder ( These manage overall UI colors for NvChad like statusline , tabline , file tree colors etc)

 (PART 1)
- Making your own theme is very very easy. You have to check the lua/themes folder , for now it just has onedark.lua and gruvbox.lua.
- create another file in the themes folder example , chad.lua .
- copy all of the config from onedark.lua or gruvbox.lua , to chad.lua
- Now change all the 29 hex colors in the colors table , dont change the variable names in the table or you'll break everything!
- Those hex colors must match the theme you want like nordish color palettes etc.
- Ok now once the chad.lua has all sexy colors set then go to init.lua and set the theme: 
  ```g.nvchad_theme = "chad"  ```
 
- If you dont understand the variables under the colors table of your theme , just cd into your nvim config and search the variable ( space + f + w ) and check wherever its used! 

<img src="https://user-images.githubusercontent.com/59060246/124415092-b5702280-dd71-11eb-8cd6-48555e5baedd.png">
<br>
 (PART 2)

- Go to [repo](https://github.com/siduck76/nvim-base16.lua/blob/master/lua/base16.lua#L345)
- If you want nord syntax highlighting for chad.lua then just search "nord" in that repo , confirm that nord is named as nord only 
- Go to init.lua
```base16(base16.themes["nord"], true) ```

 (PART 3)

- Set Bg color on your terminal , done :) 

 (PART 4)

- The colors table in chad.lua is then used by highlights.lua , statusline.lua and file-icons.lua so make sure all the colors are pretty! 