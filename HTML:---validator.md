# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  LCD 47 <lcd047@gmail.com>

__Validator__ is a non-DTD-based HTML checker.  See [the project's page][2]
for details.

You can instruct syntastic to use the [online service][0], or you can
install [vnu.jar][1] and run it as a HTTP server:
```sh
$ java -Xss512k -cp /path/to/vnu.jar nu.validator.servlet.Main 8888
```

## Requirement

This checker uses [curl(1)][3].

## Checker options

<dl>
<dt>g:syntastic_html_validator_api (string; default: 'http://validator.nu/')</dt>
<dd>URL of the service to use for checking; leave it to the default to run the checks against <code>https://validator.nu/</code>, or set it to <code>http://localhost:8888/</code> if you have <a href="https://github.com/validator/validator/releases/latest">vnu.jar</a> installed, and you're running it as a <a href="http://validator.github.io/validator/#standalone">standalone HTTP server</a></dd>
<dt>g:syntastic_html_validator_parser (string; default: empty)</dt>
<dd>parser to use; legal values are: <code>xml</code>, <code>xmldtd</code>, <code>html</code>, <code>html5</code>, <code>html4</code>, <code>html4tr</code>; set it to <code>html5</code> to check HTML5 files;  see the <a href="https://wiki.whatwg.org/wiki/Validator.nu_Common_Input_Parameters#parser">wiki</a> for reference</dd>
<dt>g:syntastic_html_validator_nsfilter (string; default: empty)</dt>
<dd>sets the <code>nsfilter</code> for the parser; see the <a href="https://wiki.whatwg.org/wiki/Validator.nu_Common_Input_Parameters#nsfilter">wiki</a> for details</dd>
<dt>g:syntastic_html_validator_exec (string; default: 'curl')</dt>
<dd>path to the <code>curl</code> executable; override it with a full path if your <a href="http://curl.haxx.se/">curl(1)</a> is not installed in a standard location</dd>
</dl>

## Notes

Non-zero exit codes from `curl` are signaled by syntastic with messages
such as:
```
syntastic: error: checker html/validator returned abnormal status 26
```
You can lookup the meaning of these codes in [curl's manual][4].

This checker doesn't call the `makeprgBuild()` function, and thus it
ignores the usual `g:syntastic_html_validator_<option>` variables.  The
only exception is `g:syntastic_html_validator_exec`, which can be used
to override the path to the `curl` executable.

[0]: https://validator.nu/
[1]: https://github.com/validator/validator/releases/latest
[2]: http://validator.github.io/validator/
[3]: http://curl.haxx.se/
[4]: http://curl.haxx.se/docs/manpage.html#EXIT

