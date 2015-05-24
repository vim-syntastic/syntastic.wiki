A very useful tool for debugging this kind of problems is Vim's built-in profiler (see `:help profiler`).  In order to enable profiling for syntastic, you need to add two lines (or something equivalent) to your vimrc (__not__ to gvimrc):
```vim
profile start syntastic.log
profile! file */syntastic/*
```
(assuming your copy of syntastic lives in a directory creatively named `syntastic`).  These lines have to be executed __before__ syntastic is loaded, so you need to put them before any package manager such as [pathogen](https://github.com/tpope/vim-pathogen) or [vundle](https://github.com/gmarik/vundle).  The log file is created in the current directory, and is written when you quit Vim.