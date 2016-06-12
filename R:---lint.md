# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  LCD 47 <lcd047@gmail.com>

This is a style checker for [R][0] files, using the __R__ package
[lint][1].

## Checker option

<dl>
<dt>g:syntastic_r_lint_styles (string; default: "lint.style")</dt>
<dd>R list of style tests to apply.</dd>
</dl>

Set `g:syntastic_r_lint_styles` to something like this:
```vim
let g:syntastic_r_lint_styles = 'list(spacing.indentation.notabs, spacing.indentation.evenindent)'
```
See [lint's manual][2] for possible values.

## Limitations

The checker uses column numbers only when running into syntax errors.
If you're checking files containing tab characters, then Vim's `tabstop`
must match __R__'s idea of tabstop, otherwise column numbers will be
shifted.  At the time of this writing, __R__'s tabstop is hardcoded to
8, so you should probably add something like this to your vimrc:
```vim
set tabstop=8
```
The __lint__ package will only show at most 5 messages of a kind.  At
the time of this writing, this is not configurable.

Beware also that the checker is pretty slow when using the default style
setting of `lint.style`.

## Note

This checker doesn't call the `makeprgBuild()` function, and thus it ignores
the usual `g:syntastic_r_lint_<option>` variables.  The only exception is
`g:syntastic_r_lint_exec`, which can still be used to override the `R`
executable.

[0]: http://www.r-project.org/
[1]: http://cran.r-project.org/web/packages/lint/
[2]: http://cran.r-project.org/web/packages/lint/lint.pdf

