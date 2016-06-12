# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

* [[avrgcc|C:---avrgcc]]
* [[checkpatch|C:---checkpatch]]
* [[clang_check|C:---clang_check]]
* [[clang_tidy|C:---clang_tidy]]
* [[cppcheck|C:---cppcheck]]
* [[gcc|C:---gcc]][\*](#nomakeprgbuild) (GCC and Clang)
* [[make|C:---make]]
* [[oclint|C:---oclint]]
* [[pc_lint|C:---pc_lint]]
* [[sparse|C:---sparse]]
* [[splint|C:---splint]]

- - -

<a name="nomakeprgbuild"></a>

__\*__ This checker doesn't use the `makeprgBuild()` function, and thus it
can't be configured with the usual `g:syntastic_<filetype>_<checker>_<option>`
variables.  Please refer to the corresponding entry to find out what other
configuration mechanisms (if any) are available for it.

