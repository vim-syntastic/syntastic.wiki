Maintainer:  Michael Robinson <mike@pagesofinterest.net>

__Flow__ is a static type checker for JavaScript, written by __Facebook__.
See [the project's page][0] for details.

## Notes

Syntastic requires __flow__ version 0.6 or later.

To use __flow__ with your projects, you must:

- [Install it][1]
- Configure your project:
```sh
cd /path/to/your/project
flow init
```
- Read the [docs][2] to find out more.  It won't work out of the box.

To use __flow__ with syntastic you might also need to start the server
manually before running Vim:
```sh
cd /path/to/your/project    
flow start
```

[0]: http://flowtype.org/
[1]: https://github.com/sindresorhus/flow-bin
[2]: http://flowtype.org/docs/existing.html
