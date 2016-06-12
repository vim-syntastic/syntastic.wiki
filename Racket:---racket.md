# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Steve Bragg <steve@empresseffects.com>

For information about __Racket__ see [the project's page][0].

## Security

This checker [executes][1] the code in the files it checks.  This is probably
fine if you wrote the files yourself, but it can be a problem if you're trying
to check third party files.  If you are 100% willing to let Vim run the code
in your files, set `g:syntastic_enable_racket_racket_checker` to 1 in your
vimrc to enable this checker:
```vim
let g:syntastic_enable_racket_racket_checker = 1
```
There is also a buffer-local version of this variable, that takes precedence
over it in the buffers where it is defined.

Please note that setting this variable doesn't automatically enable the
checker, you still need to add it to `g:syntastic_racket_checkers` if you want
to use it.

[0]: http://racket-lang.org/
[1]: https://github.com/scrooloose/syntastic/issues/1773

