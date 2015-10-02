## Development version

### Core changes

* Cleaner handling of checker versions
* Allow user to re-define `g:syntastic_<filetype>_<checker>_exec` if the checker has already been used (@lcd047)
* New option `g:syntastic_shell` (@lcd047)
* New flags for `stl_format`: `%ne`, `%nw`, `%N`, `%pe`, `%pw`, `%P` (@lcd047)
* Various bugs have been fixed.

### Syntax checker changes

* Added [[standard|JavaScript:---standard]] checker for JavaScript (@lcd047)
* Added [[smlnj|SML:---smlnj]] checker for Standard ML '97 (@lcd047)
* Added [[vint|VimL:---vint]] checker for VimL (@lcd047)
* Added [[snowcrash|API---Blueprint:---snowcrash]] checker for API Blueprint (@lcd047)
* Added [[mmc|Mercury:---mmc]] checker for Mercury (@jrahm)
* Added [[vera++|C++:---vera++]] checker for C++ (@Phyks)
* Added [[nix|Nix:---nix]] checker for Nix (@gfxmonk)
* Added [[sphinx|reStructuredText:---sphinx]] checker for Sphinx (@bukzor)
* Added [[sqlint|SQL:---sqlint]] checker for SQL (@purcell)
* Added [[flog|Ruby:---flog]] checker for Ruby (@pixelastic)
* Added [[stylint|Stylus:---stylint]] checker for Stylus (@lcd047)
* Added [[qmllint|QML:---qmllint]] checker for QML (@Lekensteyn)
* Added [[jade_lint|Jade:---jade_lint]] checker for Jade (@benjaminparnell)
* Added [[gometalinter|Go:---gometalinter]] checker for Go (@joshuarubin)
* The [[gfortran|Fortran:---gfortran]] checker now supports Intel Fortran (@omni-vi)
* The `snowcrash` checker for API Blueprint has been replaced by [[drafter|API---Blueprint:---drafter]] (@kylef)
* Removed the __shellcheck__ checker for zsh (@srstevenson)
* Various bugs have been fixed.

## 3.6.0

### Core changes

* New option `g:syntastic_exit_checks` (@lcd047)
* New option `b:syntastic_skip_checks` (@lcd047)
* New options `b:syntastic_<filetype>_<checker>_exec` and `b:syntastic_<checker>_exec` (@lcd047)
* New postprocess function `guards` (@lcd047)
* New options `g:syntastic_<filetype>_<checker>_sort` (@lcd047)
* New option `b:syntastic_mode` (@lcd047)
* New jump mode for `g:syntastic_auto_jump` (@lcd047)
* Various bugs have been fixed.

### Syntax checker changes

* Added [[pc_lint|C:---pc_lint]] checker for C and C++ (@2sb18)
* Added [[scalastyle|Scala:---scalastyle]] checker for Scala (@lcd047)
* Added [[rpmlint|Spec:---rpmlint]] checker for Linux RPM spec files (@lcd047)
* Added [[mypy|Python:---mypy]] static type checker for Python (@RussHewgill)
* Added [[mdl|Markdown:---mdl]] style checker for Markdown (@eToThePiIPower)
* Added [[igor|DocBook:---igor]] checker from DocBook SGML, nroff, and text (@lcd047)
* Added [[rnv|RelaxNG:---rnv]] checker for Relax NG (@remko)
* Added option for `closurecompiler`: `g:syntastic_javascript_closurecompiler_script` (@bjpbakker)
* Added [[bashate|Sh:---bashate]] checker for Bash scripts (@aswna)
* Added [[prospector|Python:---prospector]] checker for Python projects (@lcd047)
* Added [[reek|Ruby:---reek]] checker for Ruby (@mmozuras)
* Added [[flow|JavaScript:---flow]] checker for JavaScript (@faceleg)
* Added [[luacheck|Lua:---luacheck]] checker for Lua (@tbastos)
* Added option for [[python|Python:---python]]: `g:syntastic_python_python_use_codec` (@delfick)
* Removed the __avrgcc__ checker for Arduino (@lcd047)
* Removed the `g:syntastic_java_javac_temp_dir option` from [[javac|Java:---javac]] (@lcd047)
* Various bugs have been fixed.

## 3.5.0

### Core changes

* New option `g:syntastic_sort_aggregated_errors` (@lcd047)
* New syntax highlight groups `SyntasticStyleError` and `SyntasticStyleWarning` (@kovidgoyal)
* Lazy calls to the `IsAvailable()` functions (@lcd047)
* New option `g:syntastic_cursor_columns` (@lcd047)
* Various bugs have been fixed.

### Syntax checker changes

* Added [[lint|R:---lint]] checker for R (@lcd047)
* Added [[svtools|R:---svtools]] checker for R (@lcd047)
* Added [[scan|Haskell:---scan]] checker for Haskell (@lcd047)
* Added [[plutil|XML:---plutil]] checker for OS X and iOS plists (@lcd047)
* Added [[tslint|TypeScript:---tslint]] checker for TypeScript (@swook)
* Added [[recess|LESS:---recess]] checker for LESS and CSS (@pixelastic)
* Added [[bro|Bro:---bro]] checker for Bro (@JustinAzoff)
* Added [[cabal|Cabal:---cabal]] checker for Haskell Cabal files (@ianbollinger)
* Added [[sassc|SASS:---sassc]] checker for SASS and SCSS (@lcd047)
* Removed the __rustc__ checker for Rust, now part of the [Rust compiler package][3] (@lcd047)
* Added [[avrgcc|(v3.5.0)---Arduino:---avrgcc]] checker for Arduino's `ino` and `pde` files (@lcd047)
* Disabled the [[elixir|Elixir:---elixir]] checker by default, for [security reasons][4] (lcd047)
* Added [[clang_check|C++:---clang_check]] and [[clang_tidy|C++:---clang_tidy]] checkers for C and C++ (@bbannier)
* Added [[phplint|PHP:---phplint]] checker for PHP (@lcd047)
* A number of checker variables have been marked as deprecated (@lcd047)
* Various bugs have been fixed.

## 3.4.0

### Core changes

* Removed `g:syntastic_delayed_redraws` (@lcd047)
* New options `*_before` and `*_after` for `makeprgBuild()` (@lcd047)
* New jump mode for `g:syntastic_auto_jump` (@lcd047)
* New buffer-local user variables `b:syntastic_<filetype>_<checker>_<option>` (@lcd047)
* Overhaul of the checker registry (@lcd047)
* Speed optimisations (@lcd047)
* Various bugs have been fixed.

### Syntax checker changes

* Disabled the [[perl|Perl:---perl]] checker by default, for [security reasons][0] (lcd047)
* Removed support for YouCompleteMe (@lcd047)
* Added [[vimlint|VimL:---vimlint]] checker for VimL (@lcd047)
* Added [[bemhtmllint|BEMHTML:---bemhtmllint]] checker for BEMHTML (@SevInf)
* Added [[frosted|Python:---frosted]] checker for Python (@sergeybe)
* Added [[code-ayatollah|Racket:---code-ayatollah]] checker for Racket (@lcd047)
* Added [[makeinfo|Texinfo:---makeinfo]] checker for texinfo (@lcd047)
* Added [[avrgcc|C:---avrgcc]] checker for AVR sources (@karel-)
* Added [[gcc|ASM:---gcc]] checker for AT&T and Intel assembly files (@jrahm)
* Added [[syntaxerl|Erlang:---syntaxerl]] checker for Erlang (@locojay)
* Added [[jsxhint|JavaScript:---jsxhint]] checker for JSX (@thomasboyt)
* Various bugs have been fixed.

## 3.3.0

### Core changes

* Overhaul of the checker infrastructure (@lcd047)
* More detailed debugging (@lcd047)
* New command `:SyntasticSetLoclist` (@lcd047)
* `:SyntasticCheck` now accepts multiple parameters (@lcd047)
* `:SyntasticInfo` now takes an optional argument (@lcd047)
* Option `syntastic_quiet_warnings` is now deprecated (@lcd047)
* New options `syntastic_quiet_messages` and `syntastic_<filetype>_<checker>_quiet_messages` (@lcd047)
* Speed optimisations (@lcd047)
* Various bugs have been fixed.

### Syntax checker changes

* Added [[cppcheck|C++:---cppcheck]] checker for C/C++ (@lcd047)
* Added [[eslint|JavaScript:---eslint]] checker for JavaScript (@maksimr)
* Added [[yamlxs|YAML:---yamlxs]] checker for YAML (@colinmkeith)
* Added [[msgfmt|PO:---msgfmt]] checker for .po files (@syucream)
* Added [[limbo|Limbo:---limbo]] checker for Limbo (@powerman)
* Added [[racket|Racket:---racket]] checker for Racket (@2sb18)
* Added [[flex|Lex:---flex]] checker for Lex (@lcd047)
* Added [[bison|YACC:---bison]] checker for YACC (@lcd047)
* Added [[mxmlc|ActionScript:---mxmlc]] checker for ActionScript (@andyearnshaw)
* Added [[cgc|GLSL:---cgc]] checker for GLSL (@jrahm)
* Added [[rstcheck|reStructuredText:---rstcheck]] checker for reStructuredText (@myint)
* Added [[gotype|Go:---gotype]] checker for Go (@neeee)
* Added [[haml_lint|Haml:---haml_lint]] checker for HAML (@sds)
* Rework of the [[python|Python:---python]] checker (@lcd047)
* New command `:SyntasticJavacEditConfig` for [[javac|Java:---javac]] (@troydm)
* Added [[language_check|Text:---language_check]] grammar checker (@myint)
* Added [[jscs|JavaScript:---jscs]] checker for JavaScript (@lcd047)
* Various bugs have been fixed.

## 3.2.0

### Core changes

* Allow `g:syntastic_filetype_map` to apply to composite filetypes (@lcd047)
* Re-read `g:syntastic_mode_map` at each attempted check (@lcd047)
* New config variable `g:syntastic_delayed_redraws` (@lcd047)
* New config variable `g:syntastic_id_checkers` (@lcd047)
* Various bugs have been fixed.

### Syntax checker changes

* Added [[swiffer|Dust:---swiffer]] checker for Dust.js (@smfoote)
* Rework of the `gcc` checkers (@lcd047)
* Rework of the [[perl|Perl:---perl]] checker (@lcd047)
* Added [[handlebars|Handlebars:---handlebars]] checker for Handlebars (@mutewinter)
* Added [[foodcritic|Chef:---foodcritic]] checker for Chef (@dougireton)
* Added [[rubylint|Ruby:---rubylint]] checker for Ruby (@YorickPeterse)
* Added [[shellcheck|Sh:---shellcheck]] checker for sh (@lcd047)
* Added [[scss_lint|SCSS:---scss_lint]] checker for SCSS (@sds)
* Various bugs have been fixed.

## 3.1.0

### Core changes

* Added simple debug message system `:let g:syntastic_debug=1` to activate (@scrooloose)
* Added `:SyntasticInfo` command (@scrooloose)
* Refactor notifier mechanisms into notifier classes (@lcd047)
* Syntastic no longer calls `:quit` (@kovidgoyal)
* New option `g:syntastic_check_on_wq` (@lcd047)
* New option `g:syntastic_ignore_files` (@lcd047)
* New option `g:syntastic_filetype_map` (@lcd047)
* New command `:SyntasticReset` (@lcd047)
* New option `g:syntastic_aggregate_errors` (@lcd047)
* Many optimisations and speed improvements (@lcd047)
* Many bugs fixed.

### Syntax checker changes

* Added [[govet|Go:---govet]] for google go (@kisielk)
* Rework of [[w3|HTML:---w3]] (@lcd047)
* Added [[py3kwarn|Python:---py3kwarn]] for Python 3 (@liamcurry)
* Added [[rubocop|Ruby:---rubocop]] checker for ruby (@roktas)
* Added [[splint|C:---splint]] checker for C (@lcd047)
* Added [[llvm|LLVM:---llvm]]  checker (@superjoe30)
* Added [[pep8|Python:---pep8]] checker for Python (@lcd047)
* Added [[mandoc|nroff:---mandoc]] checker for nroff (@lcd047)
* Added [[podchecker|POD:---podchecker]] checker for POD (@lcd047)
* Added [[oclint|C:---oclint]] checker for C, C++, and Objective-C (@unc0)
* Added [[atdtool|Text:---atdtool]] spelling, style, and grammar checker (@lcd047)
* Added checkers for Objective-C++
* Added [[golint|Go:---golint]] checker for Go (@hirochachacha)
* Added [[cobc|COBOL:---cobc]] checker for COBOL (@lcd047)
* Split [[puppetlint|Puppet:---puppetlint]] into separate checkers [[puppet|Puppet:---puppet]] and [[puppetlint|Puppet:---puppetlint]] (@lcd047)
* Made the [[haxe|Haxe:---haxe]] checker aware of [Vaxe][1] (@jdonaldson)
* Improved maven management for the [[javac|Java:---javac]] checher (@jvenant)
* Improved working with mix projects for [[elixir|Elixir:---elixir]] (@thomas-holmes)
* Added [[hss|HSS:---hss]] checker for [HSS][2] (@jdonaldson)
* Added [[pylama|Python:---pylama]] checker for Python (@lcd047)
* Added [[fsc|Scala:---fsc]] checker for Scala (@kongo2002)
* New options `g:syntastic_html_tidy_blocklevel_tags`, `g:syntastic_html_tidy_inline_tags`, and `g:syntastic_html_tidy_empty_tags` for the [[tidy|HTML:---tidy]] checker (@anshul)
* The __gentoo-metadata__ filetype is now an alias to __xml__; the [[docs|Gentoo---Metadata:---xmllint]] still apply (@lcd047)
* Split [[ghc-mod|Haskell:---ghc-mod]] into separate checkers [[ghc-mod|Haskell:---ghc-mod]] and [[hlint|Haskell:---hlint]] (@zenzike)
* Added [[verilator|Verilog:---verilator]] checker for Verilog (@Kocha)
* Added [[asciidoc|AsciiDoc:---asciidoc]] checker for AsciiDoc (@lcd047)
* Added [[pep257|Python:---pep257]] checker for Python docstrings (@marc2982)
* Many bugs fixed.

## 3.0.0

There have been almost 570 commits since version 2.3.0 so the changes are simply too many to list individually. Some highlights:

### Core changes

* Massively refactor the core code and the interface to the checkers. Checkers are now objects in the core and many can be loaded per filetype simultaneously.
* Allow checkers to be chained together - see `:help syntastic-checker-options.`
* Add a param to `:SyntasticCheck` to allow a specific checker to be called.
* Don't clobber the location list by default - see `:help syntastic_always_populate_loc_list` to override this.
* Allow the error signs to be customised - see `:help syntastic_error_symbol`.

### Syntax checker changes

* Many new and updated checkers.
* Refactor most checkers to use a new system of makeprg generation. This allows users to override parts of the syntax checker shell command easily. See `:help syntastic-config-makeprg`.

[0]: https://github.com/scrooloose/syntastic/issues/1013
[1]: https://github.com/jdonaldson/vaxe
[2]: http://ncannasse.fr/projects/hss
[3]: https://github.com/rust-lang/rust/
[4]: https://github.com/scrooloose/syntastic/issues/1141
[5]: https://github.com/scrooloose/syntastic/issues/1326
