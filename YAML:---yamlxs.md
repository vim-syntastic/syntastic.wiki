# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  LCD 47 <lcd047@gmail.com>

This is a syntax checker for YAML 1.1 using the Perl module [`YAML::XS`][0].

## Checker options

<dl>
<dt>g:syntastic_perl_interpreter (string; default: 'perl')</dt>
<dd>The perl interpreter to use.</dd>
<dt>g:syntastic_perl_lib_path (list; default: [])</dt>
<dd>List of include directories to be added to the perl command line.  Example:</dd>
</dl>
```vim
let g:syntastic_perl_lib_path = [ '/usr/local/lib/perl5/auto' ]
```

## Note

The variable `g:syntastic_perl_interpreter` is shared with the
[[perl/perl|Perl:---perl]] checker.  If for some reasons you don't want
to use the same interpreter for both checkers, you can override it
locally by setting `g:syntastic_yaml_yamlxs_exec`.

[0]: https://metacpan.org/pod/YAML::XS

