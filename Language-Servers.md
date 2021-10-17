There are several preconfigured language servers out of the box.
You just need to install them.

### Bash
```sh
# npm
npm i -g bash-language-server
# yarn
yarn global add bash-language-server
```

### CSS
```sh
# npm
npm install -g vscode-langservers-extracted
# yarn
yarn global add vscode-langservers-extracted
```

### HTML
```sh
# npm
npm install -g vscode-langservers-extracted
# yarn
yarn global add vscode-langservers-extracted
```

### JavaScript and TypeScript
```sh
# npm
npm install -g typescript typescript-language-server
# yarn
yarn global add typescript typescript-language-server
```

### Python
* pyright
```sh
# npm
npm i -g pyright
# yarn
yarn global add pyright
```
* jedi-language-server
```sh
pip install -U jedi-language-server
```
* pylsp
```sh
pip install -U 'python-lsp-server[all]'
```

### VimL
```sh
# npm
npm install -g vim-language-server
# yarn
yarn global add vim-language-server
```

### YAML
```sh
# npm
npm install -g yaml-language-server
# yarn
yarn global add yaml-language-server
```

### JSON
```sh
# npm
npm install -g vscode-langservers-extracted
# yarn
yarn global add vscode-langservers-extracted
```

### Ruby
`gem install --user-install solargraph`

### Vue
```sh
# npm
npm install -g vls
# yarn
yarn global add vls
```

### PHP
```bash
mkdir ~/.config/nvim/ls/
cd ~/.config/nvim/ls/
git clone git@github.com:phpactor/phpactor
cd phpactor
composer install
cd /usr/local/bin
sudo ln -s ~/your/projects/phpactor/bin/phpactor phpactor
```

### Go
`GO111MODULE=on go get golang.org/x/tools/gopls@latest`

### Lua
* You need to install ninja before you build the language server.
```sh
# MacOS
brew install ninja
# Arch Linux
sudo pacman -S ninja
# Windows
choco install ninja
```
* Then clone the repo
```sh
mkdir ~/.config/nvim/ls/
cd ~/.config/nvim/ls/
git clone https://github.com/sumneko/lua-language-server
cd lua-language-server
git submodule update --init --recursive
```

* After cloning you need to build it
```sh
# MacOS
cd 3rd/luamake
compile/install.sh
cd ../..
./3rd/luamake/luamake rebuild
# Linux
cd 3rd/luamake
compile/install.sh
cd ../..
./3rd/luamake/luamake rebuild
# Windows
cd 3rd\luamake
compile\install.bat
cd ..\..
3rd\luamake\luamake.exe rebuild
```

#### You can find other language servers over [here](https://github.com/neovim/nvim-lspconfig/blob/master/CONFIG.md)