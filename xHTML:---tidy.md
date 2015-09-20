Maintainer:  Martin Grenfell <martin.grenfell@gmail.com>

__HTML Tidy__ is a syntax checker and formatter for HTML.  See the [HTML Tidy
Library Project page][0] for more information about `tidy` and installation
instructions.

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
