Maintainer:  LCD 47 <lcd047@gmail.com>

__Prospector__ is a static analysis tool for Python.  It brings together
the functionality of other tools such as [pylint][1], [pyflakes][4],
[pep8][2], [pep257][3], and [McCabe complexity][5].  See the project's
[official documentation][0] for details.

## Option

<dl>
<dt>g:syntastic_prospector_base_dir (string; default: unset)</dt>
<dd>Base directory of the project to check.</dd>
</dl>

__Prospector__ is intended to check Python projects rather than individual
files.  The checker assumes the current file is part of such a project, and
tries to figure out said project's base directory:

1. If variables `b:syntastic_prospector_base_dir` or
   `g:syntastic_prospector_base_dir` are set, they are assumed to point to
   the base directory of the project and their value is used;

2. Otherwise, files named `setup.py` and `__init__.py` are searched (in
   that order) in the base directory of the current file and upwards; if
   found, their base directory is used;
3. Otherwise, the base directory of the current file is used.

__Prospector__ is then run in the base directory of the project.

[0]: http://prospector.readthedocs.org/en/latest/
[1]: http://www.pylint.org/
[2]: https://github.com/jcrocholl/pep8
[3]: https://github.com/GreenSteam/pep257
[4]: https://launchpad.net/pyflakes
[5]: http://nedbatchelder.com/blog/200803/python_code_complexity_microtool.html
