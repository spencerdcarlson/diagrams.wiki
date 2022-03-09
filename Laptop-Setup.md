## Files
<details>
  <summary>~/.vimrc</summary>
  
  ```bash
"plugins"
"using vim-plug as a plugin manager: https://bit.ly/2EFJHCX"
"Install Using `curl -fLo ~/.vim/autoload/plug.vim --create-dirs https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim`"
call plug#begin('~/.vim/plugged')
"Sidebar file explorer"
Plug 'scrooloose/nerdtree'
"fuzzy search for file"
Plug 'ctrlpvim/ctrlp.vim'
"javascript & JSX syntax highlighting"
Plug 'pangloss/vim-javascript'
Plug 'mxw/vim-jsx'
"async linter"
Plug 'w0rp/ale'
"async API cmd to use with prettier"
Plug 'skywind3000/asyncrun.vim'
"Snake"
Plug 'johngrib/vim-game-snake'
"Markdown preview"
Plug 'previm/previm'
"Elixir"
Plug 'slashmili/alchemist.vim' 
"Python"
Plug 'davidhalter/jedi-vim'
Plug 'pycqa/pylint'
"Themes"
Plug 'neozenith/estilo-xoria256'
call plug#end()

"use 2 spaces instead of tabs"
set expandtab
set shiftwidth=2
set softtabstop=2

"default theme"
colorscheme xoria256
"turn on line numbers""
set nu

"Run eslint on JS file save"
autocmd BufWritePost *.js AsyncRun -post=checktime ./node_modules/.bin/eslint --fix %

"NERDTree"
let NERDTreeShowHidden=1
"open on directory"
autocmd StdinReadPre * let s:std_in=1
autocmd VimEnter * if argc() == 1 && isdirectory(argv()[0]) && !exists("s:std_in") | exe 'NERDTree' argv()[0] | wincmd p | ene | exe 'cd '.argv()[0] | endif
"workaround for the ^G character on MacOS - https://bit.ly/2HciOcv"
let g:NERDTreeNodeDelimiter = "\u00a0"

"previm default browser"
let g:previm_open_cmd = 'open -a Safari'
```
</details>

```bash
# install vim-plug
curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
  https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
# Reload ~/.vimrc
vim ~/.vimrc
:PlugInstall
```
