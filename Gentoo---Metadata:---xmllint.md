# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  James Rowe <jnrowe@gmail.com>

The DTDs required to validate `metadata.xml` files are available in
`$PORTDIR/metadata/dtd`, and these local files can be used to significantly
speed up validation.  You can create a catalog file with:
```sh
xmlcatalog --create --add rewriteURI http://www.gentoo.org/dtd/ \
    ${PORTDIR:-/usr/portage}/metadata/dtd/ /etc/xml/gentoo
```
See [xmlcatalog][0] for more information.

[0]: http://www.xmlsoft.org/catalog.html

