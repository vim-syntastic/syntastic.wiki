# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Martin Grenfell <martin.grenfell@gmail.com>

__W3__ is the W3C Markup Validator for HTML.  See [the project's page][2] for
details.

You can instruct syntastic to use the [online service][3], or you can install
it from [sources][4] and run it as a local service.

## Requirement

This checker uses [curl(1)][0].

## Checker options

<dl>
<dt>g:syntastic_html_w3_api (string; default: 'http://validator.w3.org/check')</dt>
<dd>URL of the service to use for checking; leave it to the default to run the checks against <code>http://validator.w3.org/</code>, or set it to <code>http://localhost/w3c-validator/check</code> if you're running a local service</dd>
<dt>g:syntastic_html_w3_exec (string; default: 'curl')</dt>
<dd>path to the <code>curl</code> executable; override it with a full path if your <a href="http://curl.haxx.se/">curl(1)</a> is not installed in a standard location</dd>
</dl>

## Notes

Non-zero exit codes from `curl` are signaled by syntastic with messages
such as:
```
syntastic: error: checker html/w3 returned abnormal status 26
```
You can lookup the meaning of these codes in [curl's manual][1].

This checker doesn't call the `makeprgBuild()` function, and thus it
ignores the usual `g:syntastic_html_w3_<option>` variables.  The only
exception is `g:syntastic_html_w3_exec`, which can be used to override
the `curl` executable.

[0]: http://curl.haxx.se/
[1]: http://curl.haxx.se/docs/manpage.html#EXIT
[2]: https://validator.w3.org/source/
[3]: http://validator.w3.org/
[4]: https://github.com/w3c/markup-validator/

