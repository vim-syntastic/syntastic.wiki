# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  LCD 47 <lcd047@gmail.com>

For details about __perlcritic__ see:

* [The project's page][0]
* [Perl::Critic at MetaCPAN][1]

## Checker options

<dl>
<dt>g:syntastic_perl_perlcritic_thres (integer; default: 5)</dt>
<dd>error threshold: policy violations with a severity above this value are highlighted as errors, the others are warnings</dd>
<dt>g:syntastic_perl_perlcritic_args (string; default: empty)</dt>
<dd>command line options to pass to perlcritic</dd>
</dl>

## Note

You can also override the format of __perlcritic__ messages, for example:
```vim
let g:syntastic_perl_perlcritic_post_args = '--verbose "\%s:\%f:\%l:\%c: \%p: \%m\n"'
```
Just make sure to leave alone the leading `\%s:\%f:\%l:\%c:`.

[0]: http://perlcritic.com/
[1]: https://metacpan.org/module/Perl::Critic

