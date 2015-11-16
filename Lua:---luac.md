Maintainer:  Gregor Uhlenheuer <kongo2002@gmail.com>

__luac__ is a compiler for Lua.  See the tool's [manual][0] for
details.

## Note

Beware that __luac__ truncates filenames when the full path of the files
involved is longer than a certain fixed amount (60 characters). Syntastic
can't detect this situation, and will silently ignore error messages with
truncated filenames. This limit of 60 characters can be lifted by
increasing the `LUA_IDSIZE` definition in `src/luaconf.h` before
recompiling it.

[0]: http://www.lua.org/manual/
