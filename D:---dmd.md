# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Alfredo Di Napoli <alfredo.dinapoli@gmail.com>

## Checker options

The following options are supported:

<dl>
<dt>g:syntastic_d_compiler (string; default: 'dmd')</dt>
<dd>Compiler executable.</dd>
<dt>g:syntastic_d_errorformat (string; default: unset)</dt>
<dd>Override for the default <code>errorformat</code>.</dd>
<dt>g:syntastic_d_remove_include_errors (boolean; default: 0)</dt>
<dd>By default, errors in files included from the file being checked are shown.  Set this variable to 1 to remove messages about errors in included files.  Please note that this means syntastic will silently abort checks if there are fatal errors in one of the included files.</dd>
<dt>g:syntastic_d_compiler_options (string; default: unset)</dt>
<dd>Compilation flags (such as defines or include directories) to be passed to the checker.</dd>
<dt>g:syntastic_d_config_file (string; default: '.syntastic_d_config')</dt>
<dd>File containing additional compilation flags to be passed to the checker, [[one option per line|Configuration-Files]].</dd>
<dt>g:syntastic_d_include_dirs (array of strings; default: inferred from <code>.dub/packages</code>)</dt>
<dd>Include directories to be passed to the checker, in addition to the above compilation flags.  You can set this to something like <code>['includes', 'headers']</code>, and the corresponding <code>-Iincludes -Iheaders</code> will be added to the compilation flags.</dd>
<dt>g:syntastic_d_use_dub (boolean; default: 1)</dt>
<dd>Use <code>dub</code> to find include directories.</dd>
<dt>g:syntastic_d_dub_exec (string; default: 'dub')</dt>
<dd>Path to the <code>dub</code> executable.</dd>
<dt>b:syntastic_d_cflags (string; default: unset)</dt>
<dd>Buffer-local variable.  Additional compilation flags specific to the current buffer.</dd>
<dt>g:syntastic_d_check_header (boolean; default: 0)</dt>
<dd>If the current file is a header (namely if its extension is <code>di</code>), all checks are silently skipped.  You can force syntastic to check header files by setting the above variable to 1.</dd>
</dl>

## Note

This checker doesn't call the `makeprgBuild()` function, and thus it ignores
the usual `g:syntastic_d_dmd_<option>` variables.  The only exception is
`g:syntastic_d_dmd_exec`, which can still be used to override the checker's
executable.

