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