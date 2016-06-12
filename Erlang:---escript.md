# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Pawel Salata <rockplayer.pl@gmail.com>

__escript__ is an interpreter for [Erlang][0] programs.  See the tool's
[manual][1] for more information.

If you get warning: "behaviour X undefined" with your customize behaviour, add the following line in your vimrc:

```vim
let g:syntastic_erlc_include_path = 'ebin' " ebin is where the beam files are located
```

[0]: http://www.erlang.org/
[1]: http://www.erlang.org/doc/man/escript.html

