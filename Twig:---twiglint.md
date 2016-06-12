# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Alexander <iam.asm89@gmail.com>

__twig-lint__ is a lint tool for Twig templates.
See [the project's page][0] at GitHub for details.

### Vim and syntastic configuration

For the standalone executable, add the following to your `~/.vimrc` file:

```vim
let g:syntastic_twig_twiglint_exec = 'php'
let g:syntastic_twig_twiglint_exe = 'php /path/to/twig-lint.phar'
```

For the [composer][1] dependency __twig-lint__ must be in your `$PATH`.  No
further configuration is needed.

[0]: https://github.com/asm89/twig-lint
[1]: https://getcomposer.org/

