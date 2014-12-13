Maintainer:  Gregor Uhlenheuer <kongo2002@gmail.com>

## Note:

This checker doesn't call the `makeprgBuild()` function, and thus it ignores
the usual `g:syntastic_c_make_<option>` variables.  The only exception is
`g:syntastic_c_make_exec`, which can still be used to override the checker's
executable.
