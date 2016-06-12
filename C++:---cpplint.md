# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  LCD 47 <lcd047@gmail.com>

For details about __cpplint__ see [the project's page][0].

## Checker options

<dl>
<dt>g:syntastic_cpp_cpplint_thres (integer; default: 5)</dt>
<dd>error threshold: policy violations with a severity above this value are highlighted as errors, the others are warnings</dd>
<dt>g:syntastic_cpp_cpplint_args (string; default: `--verbose=3`)</dt>
<dd>command line options to pass to <b>cpplint</b></dd>
</dl>

## Note

By default syntastic expects the __cpplint__ script to be named `cpplint.py`.
However, if your __cpplint__ was installed with `pip`, the script's name is
`cpplint`, and you need to set `g:syntastic_cpp_cpplint_exec` accordingly:
```vim
let g:syntastic_cpp_cpplint_exec = 'cpplint'
```

[0]: https://code.google.com/p/google-styleguide/

