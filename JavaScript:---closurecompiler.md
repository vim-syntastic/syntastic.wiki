# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Motohiro Takayama <mootoh@gmail.com>

__Closure Compiler__ is a compiler for JavaScript maintained by Google.
See [the project's page][0] for details.

## Checker options

<dl>
<dt>g:syntastic_javascript_closurecompiler_path (string; default: unset)</dt>
<dd>path to <code>google-closure-compiler.jar</code></dd>
<dt>g:syntastic_javascript_closurecompiler_script (string; default: unset)</dt>
<dd>path to a closurecompiler executable script.</dd>
</dl>

In order to enable the checker you have to set exactly one of
these options.  If you have a package manager (such as Homebrew)
that installs a shell script that runs __Closure Compiler__, point
`g:syntastic_javascript_closurecompiler_script` to that script.
Otherwise set `g:syntastic_javascript_closurecompiler_path` to point to
the __Closure Compiler__ jar.

[0]: https://developers.google.com/closure/compiler/

