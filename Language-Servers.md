There are several preconfigured language servers out of the box.
You just need to install them.

### Bash
`npm i -g bash-language-server`

### CSS
`npm install -g vscode-css-languageserver-bin`

### HTML
`npm install -g vscode-html-languageserver-bin`

### JavaScript and TypeScript
`npm install -g typescript typescript-language-server`

### Python
```bash
npm i -g pyright
pip install -U jedi-language-server
```


### VimL
`npm install -g vim-language-server`

### YAML
`npm install -g yaml-language-server`

### JSON
`npm install -g vscode-json-languageserver`

### Lua
* You need to install ninja before you build the language server.
```bash
# MacOS
brew install ninja
# Arch Linux
sudo pacman -S ninja
# choco install ninja
```
* Then clone the repo
```bash
mkdir ~/.config/nvim/ls/
cd ~/.config/nvim/ls/
git clone https://github.com/sumneko/lua-language-server
cd lua-language-server
git submodule update --init --recursive
```

* After cloning you need to build it
```bash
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
cd 3rd/luamake
compile/install.sh
cd ../..
./3rd/luamake/luamake rebuild
```

#### There you go! You have the language servers setup!