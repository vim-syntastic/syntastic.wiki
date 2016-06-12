# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  LCD 47 <lcd047@gmail.com>

For details about __cobc__ see [OpenCOBOL][0].

## Checker options

The following options are supported:

<dl>
<dt>g:syntastic_cobol_compiler (string; default: 'cobc')</dt>
<dd>Compiler executable.</dd>
<dt>g:syntastic_cobol_errorformat (string; default: unset)</dt>
<dd>Override for the default <code>errorformat</code>.</dd>
<dt>g:syntastic_cobol_remove_include_errors (boolean; default: 0)</dt>
<dd>By default, errors in files included from the file being checked are shown.  Set this variable to 1 to remove messages about errors in included files.  Please note that this means syntastic will silently abort checks if there are fatal errors in one of the included files.</dd>
<dt>g:syntastic_cobol_compiler_options (string; default: unset)</dt>
<dd>Compilation flags (such as <code>-std=cobol2002</code>) to be passed to the checker.</dd>
<dt>g:syntastic_cobol_config_file (string; default: '.syntastic_cobol_config')</dt>
<dd>File containing additional compilation flags to be passed to the checker, [[one option per line|Configuration-Files]].</dd>
<dt>g:syntastic_cobol_include_dirs (array of strings; default: [])</dt>
<dd>Include directories to be passed to the checker, in addition to the above compilation flags.  You can set this to something like <code>['includes', 'headers']</code>, and the corresponding <code>-Iincludes -Iheaders</code> will be added to the compilation flags.</dd>
<dt>b:syntastic_cobol_cflags (string; default: unset)</dt>
<dd>Buffer-local variable.  Additional compilation flags specific to the current buffer.</dd>
</dl>

## Note

This checker doesn't call the `makeprgBuild()` function, and thus it ignores
the usual `g:syntastic_cobol_cobc_<option>` variables.  The only exception
is `g:syntastic_cobol_cobc_exec`, which can still be used to override the
checker's executable.

[0]: http://www.opencobol.org/

