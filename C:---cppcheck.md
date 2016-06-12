# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  LCD 47 <lcd047@gmail.com>

__Cppcheck__ is a static analysis tool for C/C++ code.
See [the project's page][0] for details.

## Checker option

The setting `g:syntastic_cppcheck_config_file` allows you to define a file that
contains additional compiler arguments like include directories or CFLAGS. If
none is given, the filename defaults to `.syntastic_cppcheck_config`. This file
is expected to contain [[one cppcheck option per line|Configuration-Files]].

[0]: http://cppcheck.sourceforge.net/

