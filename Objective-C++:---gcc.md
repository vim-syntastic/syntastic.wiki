# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Gregor Uhlenheuer <kongo2002@gmail.com>

## Checker options

The following options are supported:

<dl>
<dt>g:syntastic_objcpp_compiler (string; default: 'gcc', or 'clang' if GCC is not found)</dt>
<dd>Compiler executable.</dd>
<dt>g:syntastic_objcpp_errorformat (string; default: unset)</dt>
<dd>Override for the default <code>errorformat</code>.</dd>
<dt>g:syntastic_objcpp_remove_include_errors (boolean; default: 0)</dt>
<dd>By default, errors in files included from the file being checked are shown.  Set this variable to 1 to remove messages about errors in included files.  Please note that this means syntastic will silently abort checks if there are fatal errors in one of the included files.</dd>
<dt>g:syntastic_objcpp_compiler_options (string; default: unset)</dt>
<dd>Compilation flags (such as defines or include directories) to be passed to the checker.</dd>
<dt>g:syntastic_objcpp_config_file (string; default: '.syntastic_objcpp_config')</dt>
<dd>File containing additional compilation flags to be passed to the checker, [[one option per line|Configuration-Files]].</dd>
<dt>g:syntastic_objcpp_include_dirs (array of strings; default: [])</dt>
<dd>Include directories to be passed to the checker, in addition to the above compilation flags.  You can set this to something like <code>['includes', 'headers']</code>, and the corresponding <code>-Iincludes -Iheaders</code> will be added to the compilation flags.</dd>
<dt>g:syntastic_objcpp_no_default_include_dirs (boolean; default: 0)</dt>
<dd>By default syntastic adds a number of common include directories to the compilation flags, namely <code>-I. -I.. -Iinclude -Iincludes -I../include -I../includes</code>.  You can disable this behaviour by setting the above variable to 1.</dd>
<dt>b:syntastic_objcpp_cflags (string; default: unset)</dt>
<dd>Buffer-local variable.  Additional compilation flags specific to the current buffer.</dd>
<dt>g:syntastic_objcpp_check_header (boolean; default: 0)</dt>
<dd>If the current file is a header (namely if its extension is <code>h</code>), all checks are silently skipped.  You can force syntastic to check header files by setting the above variable to 1.</dd>
</dl>

## Note

This checker doesn't call the `makeprgBuild()` function, and thus it ignores
the usual `g:syntastic_objcpp_gcc_<option>` variables.  The only exception
is `g:syntastic_objcpp_gcc_exec`, which can still be used to override the
checker's executable.

