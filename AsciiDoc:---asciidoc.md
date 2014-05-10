Maintainer:  LCD 47 <lcd047@gmail.com>

__Asciidoc__ is a translator for [AsciiDoc][0] documents.

## Note:

If you add arguments to __asciidoc__ you need to prepend
`syntastic#c#GetNullDevice()` to the argument list:
```vim
let g:syntastic_asciidoc_asciidoc_args = '-d manpage ' . syntastic#c#GetNullDevice()
```

[0]: http://asciidoc.org/
