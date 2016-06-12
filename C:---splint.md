# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  LCD 47 <lcd047@gmail.com>

__Splint__ is a tool for statically checking C programs for security
vulnerabilities, see [the official page][0] for details.

## Checker options

<dl>
<dt>g:syntastic_splint_config_file (string; default: '.syntastic_splint_config')</dt>
<dd>file containing project-specific options to be passed to <b>splint</b> (such as defines or include directories), [[one option per line|Configuration-Files]].</dd>
</dl>

[0]: http://www.splint.org/

