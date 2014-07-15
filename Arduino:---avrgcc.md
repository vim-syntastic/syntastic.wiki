Maintainer:  Karel <karelishere@gmail.com>

__avr-gcc__ is a checker for [Arduino][0]'s `ino` and `pde` files using
[avr-gcc][1].

## Checker option:

Setting `g:syntastic_avrgcc_config_file` allows you to
define a file that contains additional compiler arguments like include
directories or CFLAGS. The file is expected to contain
[[one option per line|Configuration-Files]]. If no filename is given, it
defaults to `.syntastic_avrgcc_config`:
```vim
let g:syntastic_c_avrgcc_config_file = '.config'
```

[0]: http://arduino.cc/
[1]: http://gcc.gnu.org/wiki/avr-gcc
