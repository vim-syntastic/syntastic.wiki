# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  LCD 47 <lcd047@gmail.com>

__Standard__ is a code style checker for JavaScript.
See [the project's page][0] for more information.

## Note

Most forks of __standard__ can also be used with syntastic.  Just
set `g:syntastic_javascript_standard_generic` to 1, and point
`g:syntastic_javascript_standard_exec` to the fork's executable.
For example to use [happiness][1] instead of __standard__:
```vim
let g:syntastic_javascript_checkers = ['standard']
let g:syntastic_javascript_standard_exec = 'happiness'
let g:syntastic_javascript_standard_generic = 1
```

[0]: https://github.com/feross/standard
[1]: https://github.com/JedWatson/happiness

