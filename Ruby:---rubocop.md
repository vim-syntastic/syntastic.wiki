Maintainer:  Recai Oktaş <roktas@bil.omu.edu.tr>

__Rubocop__ is a style checker for Ruby.  See [the project's page][0]
for details.

## Notes

1. Most issues returned by __rubocop__ are warnings, so for best results
    your `g:syntastic_quiet_messages` should not filter out warnings.
2. Only __rubocop__ versions 0.12.0 and later are supported.
3. Running __rubocop__ under development versions of `ruby` is not supported,
   sorry.
4. If the `rubocop` checker is not enabled automatically by Syntastic,
   try running `rubocop --version` from the shell.  If you get warnings
   about [parser][1] expecting a different version of `ruby` than you are
   running, you can either install [this wrapper script][2] and point
   `g:syntastic_ruby_rubocop_exec` to it, or use `rbenv` or `rvm` to switch
   to a different version of `ruby`:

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

[0]: https://github.com/bbatsov/rubocop
[1]: https://github.com/whitequark/parser
[2]: https://gist.github.com/lcd047/96138909015f2f8d2d36
