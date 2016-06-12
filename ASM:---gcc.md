# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Joshua Rahm <joshuarahm@gmail.com>

Adds checking for assembly using __gcc__. The plugin supports both the AT&T and Intel dialects.

## Checker Options

The following options are supported:

<dl>
<dt>g:syntastic_asm_compiler (string; default: 'gcc')</dt>
<dd>Compiler executable.  Set it to something like <code>'mipsel-linux-gcc'</code>.</dd>
<dt>g:syntastic_asm_errorformat (string; default: unset)</dt>
<dd>Override for the default <code>errorformat</code>.</dd>
<dt>g:syntastic_asm_dialect (string; default: unset)</dt>
<dd>Normally the assembler will select the dialect to use for checking based on the file extension (AT&T for <code>.s</code>, Intel for <code>.asm</code>).  If you want to override the automatic choice set this variable to either <code>'att'</code> or <code>'intel'</code>.</dd>
<dt>g:syntastic_asm_remove_include_errors (boolean; default: 0)</dt>
<dd>By default, errors in files included from the file being checked are shown.  Set this variable to 1 to remove messages about errors in included files.  Please note that this means syntastic will silently abort checks if there are fatal errors in one of the included files.</dd>
<dt>g:syntastic_asm_compiler_options (string; default: unset)</dt>
<dd>Compilation flags (such as defines or include directories) to be passed to the assembler.  Set it to something like <code>'-mtune=native'</code>.</dd>
<dt>g:syntastic_asm_config_file (string; default: '.syntastic_asm_config')</dt>
<dd>File containing additional compilation flags to be passed to the assembler, [[one option per line|Configuration-Files]].</dd>
<dt>g:syntastic_asm_include_dirs (array of strings; default: [])</dt>
<dd>Include directories to be passed to the assembler, in addition to the above compilation flags.  You can set this to something like <code>['inc', 'asm/src/include']</code>, and the corresponding <code>-Iinc -Iasm/src/include</code> will be added to the compilation flags.</dd>
<dt>b:syntastic_asm_cflags (string; default: unset)</dt>
<dd>Buffer-local variable.  Additional compilation flags specific to the current buffer.</dd>
</dl>

## Note

This checker doesn't call the `makeprgBuild()` function, and thus it ignores
the usual `g:syntastic_asm_gcc_<option>` variables.  The only exception is
`g:syntastic_asm_gcc_exec`, which can still be used to override the checker's
executable.

