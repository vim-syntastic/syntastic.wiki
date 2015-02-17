Author: tomfogg

__xcrun__ is is part of Apple's [Xcode Tools][0].  It can be used as a checker
for __Swift__ files.  See the program's [manual][1] for details.

## Security

The checker [executes][2] the code in the files it checks.  This is probably
fine if you wrote the files yourself, but it can be a problem if you're trying
to check third party files.  If you are 100% willing to let Vim run the code
in your files, set `g:syntastic_enable_swift_xcrun_checker` to 1 in your vimrc
to enable this checker:
```vim
let g:syntastic_enable_swift_xcrun_checker = 1
```

[0]: https://developer.apple.com/xcode/
[1]: https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man1/xcrun.1.html
[2]: https://github.com/scrooloose/syntastic/issues/1326
