# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Karel <karelishere@gmail.com>

## Checker option

Setting `g:syntastic_avrgcc_config_file` allows you to
define a file that contains additional compiler arguments like include
directories or CFLAGS. The file is expected to contain
[[one option per line|Configuration-Files]]. If no filename is given, it
defaults to `.syntastic_avrgcc_config`:
```vim
let g:syntastic_c_avrgcc_config_file = '.config'
```

