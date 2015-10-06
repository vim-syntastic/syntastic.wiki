Maintainer:  claytron <robots@claytron.com>

__zptlint__ is a checker for Zope Page Templates.

## Note

In order for this plugin to be useful, you will need to set up the `zpt`
filetype in your `vimrc`:
```vim
" set up zope page templates as the zpt filetype
autocmd BufNewFile,BufRead *.pt,*.cpt,*.zpt set filetype=zpt syntax=xml
```

Then install the [zptlint][0] program, found on PyPI.

[0]: http://pypi.python.org/pypi/zptlint

