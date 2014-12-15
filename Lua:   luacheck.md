Maintainer: Thiago Bastos <tbastos@tbastos.com>

[Luacheck] is a tool for static analysis of Lua code. In contrast with the [luac checker][luac], which only flags syntax errors, this checker only flags code smells, so you probably want to enable both checkers.

Here are some sensible options:
```vim
let g:syntastic_check_on_open = 1
let g:syntastic_lua_checkers = ["luac", "luacheck"]
let g:syntastic_lua_luacheck_args = "--no-unused-args" 
```

[Luacheck]: https://github.com/mpeterv/luacheck
[luac]: Lua%3A---luac
