# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Gregor Uhlenheuer <kongo2002@gmail.com>

__luac__ is a compiler for Lua.  See the tool's [manual][0] for
details.

## Note

Beware that __luac__ truncates filenames when the full path of the files
involved is longer than a certain fixed amount.  Syntastic can't detect this
situation, and will silently ignore error messages with truncated filenames.

[0]: http://www.lua.org/manual/

