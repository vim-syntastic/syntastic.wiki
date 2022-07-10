## Deprecation Note

Syntastic is no longer maintained.

## Development version

### Core changes

* Various bugs have been fixed.

### Syntax checker changes

* Added `twigcs` checker for Twig templates (@Ciloe)
* Added `sorbet` checker for Ruby files (@tomm)
* Added `shfmt` linter for sh (@lcd047)
* Renamed `perl6` to `raku` (@lcd047)
* Removed the `lint` checker for Julia (@lcd047)
* Removed the `valac` checker for Vala (@lcd047)

## 3.10.0

### Core changes

* Various bugs have been fixed.

### Syntax checker changes

* Added `golangci_lint` linter aggregator for Go (@elvis)
* Added `remark_lint` style checker for Markdown (@pixelastic)
* Added `lynt` linter for JavaScript and TypeScript (@lcd047)
* Added checker `validator` for SVG and xHTML (@kevinoid)
* Added checker `w3` for SVG and xHTML (@kevinoid)
* Various bugs have been fixed.

## 3.9.0

### Core changes

* Various bugs have been fixed.

### Syntax checker changes

* Added `dscanner` checker for D files (@ANtlord)
* Added `solium` checker for Solidity files (@mvdbos)
* Added `hadolint` checker for dockerfiles (@jbro)
* Added `lint` checker for Julia files (@lcd047)
* Added `dennis` checker for `gettext` PO files (@lcd047)
* Added `bandit` security linter for Python (@lcd047)
* Added `cppclean` checker for C and C++ (@lcd047)
* Added `flawfinder` checker for C and C++ (@lcd047)
* Added `cmakelint` checker for CMake (@lcd047)
* Added `phpstan` checker for PHP (@przepompownia)
* Added `coffee_jshint` checker for CoffeeScript (@talos)
* Added `pug_lint_vue` checker for Vue.js (@pixelastic)
* Added `perl6` checker for Perl 6 (@nxadm)
* Added `solhint` checker for Solidity (@sohkai)
* Minimum version required for `flow` is now 0.34.0 (@lcd047)
* Cleared defaults for config file names, for [security reasons][7] (cf. [CVE-2018-11319](http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2018-11319)) (@lcd047)
* Various bugs have been fixed.

## 3.8.0

### Core changes

* New option `g:syntastic_nested_autocommands` (@lcd047)
* New flag `g:syntastic_auto_loc_list = 3` (@jasontibbitts)
* Refactor registry code to allow running checkers for "foreign" filetypes (@lcd047)
* Various bugs have been fixed.

### Syntax checker changes

* Added `basex` checker for XQuery (@james-jw)
* Added `iverilog` checker for Verilog (@Psidium)
* Added `stylelint` checker for CSS (@pixelastic)
* Added `vcom` checker for VHDL (@jevogel)
* Added `ansible_lint` checker for Ansible playbooks (@erikzaadi)
* Added `dockerfile_lint` checker for Dockerfile (@pixelastic)
* Added `slim_lint` style checker for Slim (@justCxx)
* Added `lintr` checker for R (@jimhester)
* Added `mixedindentlint` indentation checker (@sirbrillig)
* Added `yamllint` checker for YAML (@adrienverge)
* Added `textlint` natural language linter for text, Markdown, and HTML (@lcd047)
* Added `pyang` validator for YANG data models (@jdowner)
* Added `rapper` checker for RDF Turtle and RDF TriG (@seebi)
* Added `ttl` checker for RDF Turtle (@selliera)
* Added `eslint` checker for JavaScript in HTML files (@lcd047)
* Added `sass_lint` checker for SASS and SCSS (@lcd047)
* Added `tern_lint` checker for JavaScript (@lcd047)
* Added `iasl` checker for ASL (@Lekensteyn)
* Added `avrgcc` checker for AVR C++ sources (@sentinelt)
* Added `htmlhint` checker for HTML (@lcd047)
* Added `proselint` checker for text files (@lcd047 and the Proselint team)
* Renamed `jade_lint` to `pug_lint` (@acidjazz)
* Renamed `pep257` to `pydocstyle` (@rmk135)
* Renamed `pep8` to `pycodestyle` (@lcd047)
* Dropped support for `ghc-mod` versions 5.4.0 and later (@lcd047)
* Disabled the `racket` checker by default, for [security reasons][6] (@lcd047)
* Moved checker docs from the wiki to the manual (@lcd047)
* Removed the `tsc` checker for TypeScript (@lcd047)
* Removed the `ghc_mod` checker for Haskell (@lcd047)
* Various bugs have been fixed.

## 3.7.0

### Core changes

* Cleaner handling of checker versions
* Allow user to re-define `g:syntastic_<filetype>_<checker>_exec` if the checker has already been used (@lcd047)
* New option `g:syntastic_shell` (@lcd047)
* New flags for `stl_format`: `%ne`, `%nw`, `%N`, `%pe`, `%pw`, `%P` (@lcd047)
* Various bugs have been fixed.

### Syntax checker changes

* Added [[standard|(v3.7.0)---JavaScript:---standard]] checker for JavaScript (@lcd047)
* Added [[smlnj|(v3.7.0)---SML:---smlnj]] checker for Standard ML '97 (@lcd047)
* Added [[vint|(v3.7.0)---VimL:---vint]] checker for VimL (@lcd047)
* Added [[drafter|(v3.7.0)---API---Blueprint:---drafter]] checker for API Blueprint (@lcd047)
* Added [[mmc|(v3.7.0)---Mercury:---mmc]] checker for Mercury (@jrahm)
* Added [[vera++|(v3.7.0)---C++:---vera++]] checker for C++ (@Phyks)
* Added [[nix|(v3.7.0)---Nix:---nix]] checker for Nix (@gfxmonk)
* Added [[sphinx|(v3.7.0)---reStructuredText:---sphinx]] checker for Sphinx (@bukzor)
* Added [[sqlint|(v3.7.0)---SQL:---sqlint]] checker for SQL (@purcell)
* Added [[flog|(v3.7.0)---Ruby:---flog]] checker for Ruby (@pixelastic)
* Added [[stylint|(v3.7.0)---Stylus:---stylint]] checker for Stylus (@lcd047)
* Added [[qmllint|(v3.7.0)---QML:---qmllint]] checker for QML (@Lekensteyn)
* Added [[jade_lint|(v3.7.0)---Jade:---jade_lint]] checker for Jade (@benjaminparnell)
* Added [[gometalinter|(v3.7.0)---Go:---gometalinter]] checker for Go (@joshuarubin)
* The [[gfortran|(v3.7.0)---Fortran:---gfortran]] checker now supports Intel Fortran (@omni-vi)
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

* Added [[pc_lint|(v3.6.0)---C:---pc_lint]] checker for C and C++ (@2sb18)
* Added [[scalastyle|(v3.6.0)---Scala:---scalastyle]] checker for Scala (@lcd047)
* Added [[rpmlint|(v3.6.0)---Spec:---rpmlint]] checker for Linux RPM spec files (@lcd047)
* Added [[mypy|(v3.6.0)---Python:---mypy]] static type checker for Python (@RussHewgill)
* Added [[mdl|(v3.6.0)---Markdown:---mdl]] style checker for Markdown (@eToThePiIPower)
* Added [[igor|(v3.6.0)---DocBook:---igor]] checker from DocBook SGML, nroff, and text (@lcd047)
* Added [[rnv|(v3.6.0)---RelaxNG:---rnv]] checker for Relax NG (@remko)
* Added option for `closurecompiler`: `g:syntastic_javascript_closurecompiler_script` (@bjpbakker)
* Added [[bashate|(v3.6.0)---Sh:---bashate]] checker for Bash scripts (@aswna)
* Added [[prospector|(v3.6.0)---Python:---prospector]] checker for Python projects (@lcd047)
* Added [[reek|(v3.6.0)---Ruby:---reek]] checker for Ruby (@mmozuras)
* Added [[flow|(v3.6.0)---JavaScript:---flow]] checker for JavaScript (@faceleg)
* Added [[luacheck|(v3.6.0)---Lua:---luacheck]] checker for Lua (@tbastos)
* Added option for [[python|(v3.6.0)---Python:---python]]: `g:syntastic_python_python_use_codec` (@delfick)
* Removed the __avrgcc__ checker for Arduino (@lcd047)
* Removed the `g:syntastic_java_javac_temp_dir option` from [[javac|(v3.6.0)---Java:---javac]] (@lcd047)
* Various bugs have been fixed.

## 3.5.0

### Core changes

* New option `g:syntastic_sort_aggregated_errors` (@lcd047)
* New syntax highlight groups `SyntasticStyleError` and `SyntasticStyleWarning` (@kovidgoyal)
* Lazy calls to the `IsAvailable()` functions (@lcd047)
* New option `g:syntastic_cursor_columns` (@lcd047)
* Various bugs have been fixed.

### Syntax checker changes

* Added [[lint|(v3.5.0)---R:---lint]] checker for R (@lcd047)
* Added [[svtools|(v3.5.0)---R:---svtools]] checker for R (@lcd047)
* Added [[scan|(v3.5.0)---Haskell:---scan]] checker for Haskell (@lcd047)
* Added [[plutil|(v3.5.0)---XML:---plutil]] checker for OS X and iOS plists (@lcd047)
* Added [[tslint|(v3.5.0)---TypeScript:---tslint]] checker for TypeScript (@swook)
* Added [[recess|(v3.5.0)---LESS:---recess]] checker for LESS and CSS (@pixelastic)
* Added [[bro|(v3.5.0)---Bro:---bro]] checker for Bro (@JustinAzoff)
* Added [[cabal|(v3.5.0)---Cabal:---cabal]] checker for Haskell Cabal files (@ianbollinger)
* Added [[sassc|(v3.5.0)---SASS:---sassc]] checker for SASS and SCSS (@lcd047)
* Removed the __rustc__ checker for Rust, now part of the [Rust compiler package][3] (@lcd047)
* Added [[avrgcc|(v3.5.0)---Arduino:---avrgcc]] checker for Arduino's `ino` and `pde` files (@lcd047)
* Disabled the [[elixir|(v3.5.0)---Elixir:---elixir]] checker by default, for [security reasons][4] (lcd047)
* Added [[clang_check|(v3.5.0)---C++:---clang_check]] and [[clang_tidy|(v3.5.0)---C++:---clang_tidy]] checkers for C and C++ (@bbannier)
* Added [[phplint|(v3.5.0)---PHP:---phplint]] checker for PHP (@lcd047)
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

* Disabled the [[perl|(v3.4.0)---Perl:---perl]] checker by default, for [security reasons][0] (lcd047)
* Removed support for YouCompleteMe (@lcd047)
* Added [[vimlint|(v3.4.0)---VimL:---vimlint]] checker for VimL (@lcd047)
* Added [[bemhtmllint|(v3.4.0)---BEMHTML:---bemhtmllint]] checker for BEMHTML (@SevInf)
* Added [[frosted|(v3.4.0)---Python:---frosted]] checker for Python (@sergeybe)
* Added [[code-ayatollah|(v3.4.0)---Racket:---code-ayatollah]] checker for Racket (@lcd047)
* Added [[makeinfo|(v3.4.0)---Texinfo:---makeinfo]] checker for texinfo (@lcd047)
* Added [[avrgcc|(v3.4.0)---C:---avrgcc]] checker for AVR sources (@karel-)
* Added [[gcc|(v3.4.0)---ASM:---gcc]] checker for AT&T and Intel assembly files (@jrahm)
* Added [[syntaxerl|(v3.4.0)---Erlang:---syntaxerl]] checker for Erlang (@locojay)
* Added [[jsxhint|(v3.4.0)---JavaScript:---jsxhint]] checker for JSX (@thomasboyt)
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

* Added [[cppcheck|(v3.3.0)---C++:---cppcheck]] checker for C/C++ (@lcd047)
* Added [[eslint|(v3.3.0)---JavaScript:---eslint]] checker for JavaScript (@maksimr)
* Added [[yamlxs|(v3.3.0)---YAML:---yamlxs]] checker for YAML (@colinmkeith)
* Added [[msgfmt|(v3.3.0)---PO:---msgfmt]] checker for .po files (@syucream)
* Added [[limbo|(v3.3.0)---Limbo:---limbo]] checker for Limbo (@powerman)
* Added [[racket|(v3.3.0)---Racket:---racket]] checker for Racket (@2sb18)
* Added [[flex|(v3.3.0)---Lex:---flex]] checker for Lex (@lcd047)
* Added [[bison|(v3.3.0)---YACC:---bison]] checker for YACC (@lcd047)
* Added [[mxmlc|(v3.3.0)---ActionScript:---mxmlc]] checker for ActionScript (@andyearnshaw)
* Added [[cgc|(v3.3.0)---GLSL:---cgc]] checker for GLSL (@jrahm)
* Added [[rstcheck|(v3.3.0)---reStructuredText:---rstcheck]] checker for reStructuredText (@myint)
* Added [[gotype|(v3.3.0)---Go:---gotype]] checker for Go (@neeee)
* Added [[haml_lint|(v3.3.0)---Haml:---haml_lint]] checker for HAML (@sds)
* Rework of the [[python|(v3.3.0)---Python:---python]] checker (@lcd047)
* New command `:SyntasticJavacEditConfig` for [[javac|(v3.3.0)---Java:---javac]] (@troydm)
* Added [[language_check|(v3.3.0)---Text:---language_check]] grammar checker (@myint)
* Added [[jscs|(v3.3.0)---JavaScript:---jscs]] checker for JavaScript (@lcd047)
* Various bugs have been fixed.

## 3.2.0

### Core changes

* Allow `g:syntastic_filetype_map` to apply to composite filetypes (@lcd047)
* Re-read `g:syntastic_mode_map` at each attempted check (@lcd047)
* New config variable `g:syntastic_delayed_redraws` (@lcd047)
* New config variable `g:syntastic_id_checkers` (@lcd047)
* Various bugs have been fixed.

### Syntax checker changes

* Added [[swiffer|(v3.2.0)---Dust:---swiffer]] checker for Dust.js (@smfoote)
* Rework of the `gcc` checkers (@lcd047)
* Rework of the [[perl|(v3.2.0)---Perl:---perl]] checker (@lcd047)
* Added [[handlebars|(v3.2.0)---Handlebars:---handlebars]] checker for Handlebars (@mutewinter)
* Added [[foodcritic|(v3.2.0)---Chef:---foodcritic]] checker for Chef (@dougireton)
* Added [[rubylint|(v3.2.0)---Ruby:---rubylint]] checker for Ruby (@YorickPeterse)
* Added [[shellcheck|(v3.2.0)---Sh:---shellcheck]] checker for sh (@lcd047)
* Added [[scss_lint|(v3.2.0)---SCSS:---scss_lint]] checker for SCSS (@sds)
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

* Added [[govet|(v3.1.0)---Go:---govet]] for google go (@kisielk)
* Rework of [[w3|(v3.1.0)---HTML:---w3]] (@lcd047)
* Added [[py3kwarn|(v3.1.0)---Python:---py3kwarn]] for Python 3 (@liamcurry)
* Added [[rubocop|(v3.1.0)---Ruby:---rubocop]] checker for ruby (@roktas)
* Added [[splint|(v3.1.0)---C:---splint]] checker for C (@lcd047)
* Added [[llvm|(v3.1.0)---LLVM:---llvm]]  checker (@superjoe30)
* Added [[pep8|(v3.1.0)---Python:---pep8]] checker for Python (@lcd047)
* Added [[mandoc|(v3.1.0)---nroff:---mandoc]] checker for nroff (@lcd047)
* Added [[podchecker|(v3.1.0)---POD:---podchecker]] checker for POD (@lcd047)
* Added [[oclint|(v3.1.0)---C:---oclint]] checker for C, C++, and Objective-C (@unc0)
* Added [[atdtool|(v3.1.0)---Text:---atdtool]] spelling, style, and grammar checker (@lcd047)
* Added checkers for Objective-C++
* Added [[golint|(v3.1.0)---Go:---golint]] checker for Go (@hirochachacha)
* Added [[cobc|(v3.1.0)---COBOL:---cobc]] checker for COBOL (@lcd047)
* Split [[puppetlint|(v3.1.0)---Puppet:---puppetlint]] into separate checkers [[puppet|(v3.1.0)---Puppet:---puppet]] and [[puppetlint|(v3.1.0)---Puppet:---puppetlint]] (@lcd047)
* Made the [[haxe|(v3.1.0)---Haxe:---haxe]] checker aware of [Vaxe][1] (@jdonaldson)
* Improved maven management for the [[javac|(v3.1.0)---Java:---javac]] checher (@jvenant)
* Improved working with mix projects for [[elixir|(v3.1.0)---Elixir:---elixir]] (@thomas-holmes)
* Added [[hss|(v3.1.0)---HSS:---hss]] checker for [HSS][2] (@jdonaldson)
* Added [[pylama|(v3.1.0)---Python:---pylama]] checker for Python (@lcd047)
* Added [[fsc|(v3.1.0)---Scala:---fsc]] checker for Scala (@kongo2002)
* New options `g:syntastic_html_tidy_blocklevel_tags`, `g:syntastic_html_tidy_inline_tags`, and `g:syntastic_html_tidy_empty_tags` for the [[tidy|(v3.1.0)---HTML:---tidy]] checker (@anshul)
* The __gentoo-metadata__ filetype is now an alias to __xml__; the [[docs|(v3.1.0)---Gentoo---Metadata:---xmllint]] still apply (@lcd047)
* Split [[ghc-mod|(v3.1.0)---Haskell:---ghc-mod]] into separate checkers [[ghc-mod|(v3.1.0)---Haskell:---ghc-mod]] and [[hlint|(v3.1.0)---Haskell:---hlint]] (@zenzike)
* Added [[verilator|(v3.1.0)---Verilog:---verilator]] checker for Verilog (@Kocha)
* Added [[asciidoc|(v3.1.0)---AsciiDoc:---asciidoc]] checker for AsciiDoc (@lcd047)
* Added [[pep257|(v3.1.0)---Python:---pep257]] checker for Python docstrings (@marc2982)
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

[0]: https://github.com/vim-syntastic/syntastic/issues/1013
[1]: https://github.com/jdonaldson/vaxe
[2]: http://ncannasse.fr/projects/hss
[3]: https://github.com/rust-lang/rust/
[4]: https://github.com/vim-syntastic/syntastic/issues/1141
[5]: https://github.com/vim-syntastic/syntastic/issues/1326
[6]: https://github.com/vim-syntastic/syntastic/issues/1773
[7]: https://github.com/vim-syntastic/syntastic/issues/2170
