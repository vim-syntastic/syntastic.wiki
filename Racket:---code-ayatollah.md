# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  LCD 47 <lcd047@gmail.com>

__code-ayatollah__ is a style checker for Racket, written by Eli
Barzilay.

## Installation

Download [code-ayatollah.rkt][0] and point
`g:syntastic_racket_code_ayatollah_script` to it:
```vim
let g:syntastic_racket_code_ayatollah_script = '/path/to/code-ayatollah.rkt'
```
Of course, you also need [racket][1].

## Note

If you're checking files containing tab characters then Vim's `tabstop` has to
be set to 8, otherwise syntastic will highlight the errors at shifted positions.
```vim
set tabstop=8
```

[0]: http://tmp.barzilay.org/code-ayatollah.rkt
[1]: http://racket-lang.org/

