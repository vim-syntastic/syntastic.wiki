# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Thomas Boyt <me@thomasboyt.com>

__JSXHint__ is a wrapper around [JSHint][0] for linting JSX syntax,
which is inline markup-in-JS used by [React][3].

See [the project's page][4] for details.

## Installation

Install it with:
```sh
npm install -g jsxhint
```
Only versions v0.4.1 and later of __JSXHint__ are supported.  You also
need __JSHint__ v1.1.0 or later.

Once installed, you also need to configure syntastic to use it:
```vim
let g:syntastic_javascript_checkers = ['jsxhint']
```

## Note

Since __JSXHint__ is a wrapper around __JSHint__, the following note
relevant to the latter still applies:

If you're checking files containing tab characters then __JSHint__'s
idea of tabstop must match Vim's `tabstop`, otherwise syntastic will
highlight the errors at shifted positions.  By default __JSHint__'s
tabstop is 4, while Vim's default `tabstop` is 8.

In order to change __JSHint__'s tabstop you have to change its
[indent][1] config option.  One way to do that is to put it in a file
named `.jshintrc` in the current directory, the parent directories, or
your home directory.  The file is supposed to be in JSON format.  For
example:
```json
{
    "indent": 8
}
```
See [JSHint documentation][2] for more details.

Please note however that setting [indent][1] also triggers the
indentation checks in __JSHint__.  If that is undesirable, your only
other option is to leave __JSHint__'s tabstop alone, and change Vim's
`tabstop` to 4.  To change Vim's `tabstop`, you can add this to your
`vimrc`:
```vim
set tabstop=4
```

## Alternative

__JSXHint__ will not show JSX-related errors in syntastic, because failed JSX
compiles will result in the uncompiled data being passed to __JSHint__.  See
[this issue][6].  To get around this, [Syntastic-React][7] can be used as a
replacement for __JSXHint__.

[0]: http://jshint.com/
[1]: http://jshint.com/docs/options/#indent
[2]: http://jshint.com/docs/
[3]: http://facebook.github.io/react/docs/getting-started.html
[4]: https://github.com/strml/jsxhint
[6]: https://github.com/STRML/JSXHint/issues/45
[7]: https://github.com/jaxbot/syntastic-react

