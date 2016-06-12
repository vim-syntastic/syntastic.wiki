# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Martin Grenfell <martin.grenfell@gmail.com>

This checker will use your default `ruby` command, so in case that's not
the version you want you can override it as follows (example for 1.9 on
Debian-based systems):
```vim
let g:syntastic_ruby_exec = 'ruby1.9.1'
```

## Note

The variable `g:syntastic_ruby_exec` is also used by the
[[ruby/mri|Ruby:---mri]] checker, and it can be overriden by
`g:syntastic_eruby_ruby_exec`.  However, this checker doesn't
call the `makeprgBuild()` function, and thus it ignores all other
`g:syntastic_eruby_ruby_<option>` variables.

