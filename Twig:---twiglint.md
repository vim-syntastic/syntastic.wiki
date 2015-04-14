Maintainer:  Alexander <iam.asm89@gmail.com>

__twig-lint__ is a lint tool for Twig templates.
See [the project's page][0] at GitHub for details.

### Vim and Syntastic configuration

For the standalone executable, add the following to your `~/.vimrc` file:

    let g:syntastic_twig_twiglint_exec = 'php'
    let g:syntastic_twig_twiglint_exe = 'php /path/to/twig-lint.phar'

For the composer dependency, twig-lint must be in your `$PATH`, no further configuration is needed.

[0]: https://github.com/asm89/twig-lint
