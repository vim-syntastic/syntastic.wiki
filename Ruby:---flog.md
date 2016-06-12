# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Tim Carry <tim@pixelastic.com>

__flog__ is a complexity checker for Ruby files.
See [the project's page][0] for details.

## Checker options

The following options are supported:

<dl>
<dt>g:syntastic_ruby_flog_threshold_warning (number; default: 45)</dt>
<dd>threshold for warnings; functions with complexity below this number are not flagged</dd>
<dt>g:syntastic_ruby_flog_threshold_error (number; default: 90)</dt>
<dd>threshold for errors; functions with complexity above this number are flagged as errors.</dd>
</dl>

## Note

__flog__ reports complexity values as floating point numbers.  If your Vim is
not compiled with the `+float` feature, both the numbers reported by flog and
the two options above are rounded by syntastic towards zero (that is, `39.9`
is taken as `39`).

[0]: http://ruby.sadi.st/Flog.html

