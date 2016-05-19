Maintainer:  Gregor Uhlenheuer <kongo2002@gmail.com>

## Checker options

The following options are supported:

<dl>
<dt>g:syntastic_cpp_compiler (string; default: 'g++', or 'clang++' if GCC is not found)</dt>
<dd>Compiler executable.</dd>
<dt>g:syntastic_cpp_errorformat (string; default: unset)</dt>
<dd>Override for the default <code>errorformat</code>.</dd>
<dt>g:syntastic_cpp_remove_include_errors (boolean; default: 0)</dt>
<dd>By default, errors in files included from the file being checked are shown.  Set this variable to 1 to remove messages about errors in included files.  Please note that this means syntastic will silently abort checks if there are fatal errors in one of the included files.</dd>
<dt>g:syntastic_cpp_compiler_options (string; default: unset)</dt>
<dd>Compilation flags (such as defines or include directories) to be passed to the checker.</dd>
<dt>g:syntastic_cpp_config_file (string; default: '.syntastic_cpp_config')</dt>
<dd>File containing additional compilation flags to be passed to the checker, [[one option per line|Configuration-Files]].</dd>
<dt>g:syntastic_cpp_include_dirs (array of strings; default: [])</dt>
<dd>Include directories to be passed to the checker, in addition to the above compilation flags.  You can set this to something like <code>['includes', 'headers']</code>, and the corresponding <code>-Iincludes -Iheaders</code> will be added to the compilation flags.</dd>
<dt>g:syntastic_cpp_no_default_include_dirs (boolean; default: 0)</dt>
<dd>By default syntastic adds a number of common include directories to the compilation flags, namely <code>-I. -I.. -Iinclude -Iincludes -I../include -I../includes</code>.  You can disable this behaviour by setting the above variable to 1.</dd>
<dt>g:syntastic_cpp_no_include_search (boolean; default: 0)</dt>
<dd>By default syntastic looks at the first 100 lines of the file being checked, and tries to determine if it needs to include headers for some common libraries, such as glib or gtk.  It then tries to add the corresponding include directories to the compilation flags.  You can disable this behaviour by setting the above variable to 1.</dd>
<dt>g:syntastic_cpp_auto_refresh_includes (boolean; default: 0)</dt>
<dd>Used only if <code>g:syntastic_cpp_no_include_search</code> is set to a false value.  By default syntastic searches for common libraries only the first time the current file is checked.  Setting the above variable to 1 instructs syntastic to refresh the list of common libraries every time the current file is checked.  You can also force a refresh even when the above variable is 0, by <code>unlet</code>-ing the buffer variable <code>b:syntastic_cpp_includes</code>.</dd>
<dt>b:syntastic_c_cflags (string; default: unset)</dt>
<dd>Buffer-local variable.  When set, no search for common libraries is performed, and the contents of the variable are added to the compilation flags.</dd>
<dt>g:syntastic_cpp_check_header (boolean; default: 0)</dt>
<dd>If the current file is a header (namely if its extension is <code>h</code>, <code>hpp</code>, or <code>hh</code>), all checks are silently skipped.  You can force syntastic to check header files by setting the above variable to 1.</dd>
</dl>

The following options are supported:

Alternatively you can set the buffer local variable `b:syntastic_cpp_cflags`.
If this variable is set for the current buffer no search for additional
libraries is done. I.e. set the variable like this:
```vim
let b:syntastic_cpp_cflags = '-I/usr/include/libsoup-2.4'
```

## Notes

1. This checker doesn't call the `makeprgBuild()` function, and thus it
ignores the usual `g:syntastic_cpp_gcc_<option>` variables.  The only
exception is `g:syntastic_cpp_gcc_exec`, which can still be used to override
the checker's executable.

2. Please note that `clang++` from LLVM 3.8.0 on Windows systems targets VC++, so
you might [need][0] to add an explicit target to the compilation flags:
```vim
let g:syntastic_cpp_compiler_options = '-target x86_64-pc-windows-gnu'
```

[0]: http://comments.gmane.org/gmane.comp.compilers.clang.devel/47991
