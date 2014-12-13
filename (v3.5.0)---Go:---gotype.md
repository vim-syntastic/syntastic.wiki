Maintainer:  luz <ne.tetewi@gmail.com>

## Note:

This checker doesn't call the `makeprgBuild()` function, and thus it ignores
the usual `g:syntastic_go_gotype_<option>` variables.  The only exception
is `g:syntastic_go_gotype_exec`, which can still be used to override the
checker's executable.
