# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Recai Oktaş <roktas@bil.omu.edu.tr>

__Rubocop__ is a style checker for Ruby.  See [the project's page][0]
for details.

## Notes

* Most issues returned by __rubocop__ are warnings, so for best results your
`g:syntastic_quiet_messages` should not filter out warnings.
* Only __rubocop__ versions 0.12.0 and later are supported.
* Running __rubocop__ under development versions of `ruby` is not supported,
sorry.
* Mixing different versions of `ruby` is not supported either.  If the
`rubocop` checker is not enabled automatically by syntastic, try running
`rubocop --version` from the shell.  If it complains about [parser][1]
expecting a different version of `ruby` than you are running, your
configuration is not directly supported by syntastic.  While [passing around
the blame][5] for this does have a certain entertaining value, the problem
is real, since `ruby` syntax _did_ change between versions.  The solution is
to run a system such as [`rbenv`][3] or [`rvm`][4], that allows you to run
multiple versions of `ruby` without conflicts.

```sh
$ rbenv version
2.1.3 (set by /usr/local/var/rbenv/version)

$ rubocop --version
warning: parser/current is loading parser/ruby21, which recognizes
warning: 2.1.2-compliant syntax, but you are running 2.1.3.
0.26.1

$ rbenv shell 2.1.2

$ rubocop --version
0.26.1
```

* Alternatively, if you absolutely must do it the wrong way, you can also
install [this wrapper script][2] and point `g:syntastic_ruby_rubocop_exec` to
it.  However, doing that voids your guarantee.  Don't bother reporting any
problems if you do it.

[0]: https://github.com/bbatsov/rubocop
[1]: https://github.com/whitequark/parser
[2]: https://gist.github.com/lcd047/96138909015f2f8d2d36
[3]: http://rbenv.org/
[4]: https://rvm.io/
[5]: https://github.com/bbatsov/rubocop/issues/1819

