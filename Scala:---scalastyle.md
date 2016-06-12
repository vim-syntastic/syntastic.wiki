# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  LCD 47 <lcd047@gmail.com>

__Scalastyle__ is a style checker for Scala.
See [the project's page][0] for details.

Syntastic uses the [command line version][1] of __Scalastyle__.

## Checker options

<dl>
<dt>g:syntastic_scala_scalastyle_jar (string; default: `scalastyle-batch_2.10.jar`)</dt>
<dd>path to the <code>scalastyle-batch</code> jar file</dd>
<dt>g:syntastic_scala_scalastyle_config_file (string; default: `scalastyle_config.xml`)</dt>
<dd>path to the configuration file to use.</dd>
</dl>

[0]: http://www.scalastyle.org/
[1]: http://www.scalastyle.org/command-line.html

