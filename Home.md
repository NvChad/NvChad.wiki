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

```

git clone https://github.com/wbthomason/packer.nvim\
 ~/.local/share/nvim/site/pack/packer/start/packer.nvim

```

- copy lua folder and init.lua into ~/.config/nvim
- Open neovim and install all plugins , :PackerInstall (let treesitter install all its extensionsm
- Install language servers and prettier ( for autocompletion etc and code formatting , nodejs should be installed too!) , this usually depends on the language support you want to add in your neovim config.

```
 install the languages you want , check [nvim-LspInstall](https://github.com/kabouzeid/nvim-lspinstall)
 
** example** - :LspInstall html
```

To setup any language server ( which isnt supported by nvim-LspInstall) follow this guide https://github.com/neovim/nvim-lspconfig/blob/master/CONFIG.md

 

# Guides to migrate your nvim configs to init.lua -

Give these a quick read if you want to learn basic lua configuring in neovim 
- [learn lua](https://learnxinyminutes.com/docs/lua/)
- https://github.com/nanotee/nvim-lua-guide
- https://alpha2phi.medium.com/neovim-init-lua-e80f4f136030
- https://oroques.dev/notes/neovim-init/
- https://icyphox.sh/blog/nvim-lua/
 