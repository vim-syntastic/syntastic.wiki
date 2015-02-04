Maintainer:  Michael Robinson <mike@pagesofinterest.net>

__Flow__ is a static type checker for JavaScript, written by __Facebook__.
See [the project's page][0] for details.

## Note

To use flow with your projects, you must:

- [Install it][flow-bin]
- Configure your project
```
~$ flow init
```
- Configure syntastic
```
let g:syntastic_javascript_checkers=['flow']
```

Do read the [docs][1] to find out more.

[0]: http://flowtype.org/
[1]: http://flowtype.org/docs/existing.html
[flow-bin]: https://github.com/sindresorhus/flow-bin