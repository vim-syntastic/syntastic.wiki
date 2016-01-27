Maintainer:  Martin Grenfell <martin.grenfell@gmail.com>

__HTML Tidy__ is a syntax checker and formatter for HTML.  See the [HTML Tidy
Library Project page][0] for more information about `tidy` and installation
instructions.

## Note

If you need to check HTML5 sources, you might consider installing [HTML Tidy
for HTML5][1] instead.  It's a fork of [HTML Tidy][0], and it can be used
without changes by syntastic.  Just point `g:syntastic_html_tidy_exec` to it:
```vim
let g:syntastic_html_tidy_exec = '/path/to/tidy5'
```

## Checker options

<dl>
<dt>g:syntastic_html_tidy_ignore_errors (list; default: [])</dt>
<dd>list of errors to ignore</dd>
<dt>g:syntastic_html_tidy_blocklevel_tags (list; default: [])</dt>
<dd>list of additional blocklevel tags, to be added to <code><a href="http://tidy.sourceforge.net/docs/quickref.html#new-blocklevel-tags">--new-blocklevel-tags</a></code></dd>
<dt>g:syntastic_html_tidy_inline_tags (list; default: [])</dt>
<dd>list of additional inline tags, to be added to <code><a href="http://tidy.sourceforge.net/docs/quickref.html#new-inline-tags">--new-inline-tags</a></code></dd>
<dt>g:syntastic_html_tidy_empty_tags (list; default: [])</dt>
<dd>list of additional empty tags, to be added to <code><a href="http://tidy.sourceforge.net/docs/quickref.html#new-empty-tags">--new-empty-tags</a></code></dd>
</dl>

The patterns in `g:syntastic_html_tidy_ignore_errors` are case-sensitive,
and are matched as substrings (not regular expressions) against the error
messages.

Alternatively, you can ignore messages using the general mechanisms of
`g:syntastic_quiet_messages` and `g:syntastic_html_tidy_quiet_messages`.
See `:help 'syntastic_quiet_messages'` for details.

## Example

If __tidy__ produces the error `<input> proprietary attribute "role"`
and you want to ignore all errors of this specific type, add something
like this to your vimrc:
```vim
let g:syntastic_html_tidy_ignore_errors = [ '<input> proprietary attribute "role"' ]
```

[0]: http://tidy.sourceforge.net/
[1]: http://www.htacg.org/tidy-html5/
