# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Martin Grenfell <martin.grenfell@gmail.com>

__PHP_CodeSniffer__ is a style checker for PHP and CSS.
See [the project's page at GitHub][0] for details.

Install it with:
```sh
pear install PHP_CodeSniffer
```

## Note

If you're checking files containing tab characters then __PHP_CodeSniffer__'s
idea of tabstop must match Vim's `tabstop`, otherwise syntastic will highlight
the errors at shifted positions.  By default syntastic does that by adding
an option `--tab-width=&tabstop` to __PHP_CodeSniffer__, but that option
also instructs __PHP_CodeSniffer__ to expand tabs, and some code sniffers
(f.i. CakePHP[1]) insist on indenting lines with tabs. To work around the
resulting mess if you're using one of these sniffers, set `--tab-width=0` and
`&tabstop` to 8:
```vim
let g:syntastic_php_phpcs_args='--tab-width=0'
set tabstop=8
```

[0]: https://github.com/squizlabs/PHP_CodeSniffer/
[1]: https://github.com/cakephp/cakephp-codesniffer

