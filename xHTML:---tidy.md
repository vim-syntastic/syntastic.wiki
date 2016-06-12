# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Martin Grenfell <martin.grenfell@gmail.com>

__HTML Tidy__ is a syntax checker and formatter for HTML.
See [the project's page][0] for more information.

## Checker options

<dl>
<dt>g:syntastic_xhtml_tidy_ignore_errors (list; default: [])</dt>
<dd>list of errors to ignore.</dd>
</dl>

The patterns in `g:syntastic_xhtml_tidy_ignore_errors` are case-sensitive,
and are matched as substrings (not regular expressions) against the error
messages.

Alternatively, you can ignore messages using the general mechanisms of
`g:syntastic_quiet_messages` and `g:syntastic_xhtml_tidy_quiet_messages`.
See `:help 'syntastic_quiet_messages'` for details.

[0]: http://tidy.sourceforge.net/

