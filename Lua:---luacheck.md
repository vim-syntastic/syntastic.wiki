# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Thiago Bastos <tbastos@tbastos.com>

[Luacheck][0] is a tool for static analysis of Lua code. In contrast
to [luac][1] which only flags syntax errors, this checker detects code
smells, so you probably want to enable both when available.

Here are some sensible options:
```vim
let g:syntastic_check_on_open = 1
let g:syntastic_lua_checkers = ["luac", "luacheck"]
let g:syntastic_lua_luacheck_args = "--no-unused-args" 
```

[0]: https://github.com/mpeterv/luacheck
[1]: Lua%3A---luac

