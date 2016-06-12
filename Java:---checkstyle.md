# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainer:  Dmitry Geurkov <d.geurkov@gmail.com>

__Checkstyle__ is a style checker for Java.
See [the project's page][0] for details.

## Checker options

<dl>
<dt>g:syntastic_java_checkstyle_classpath (string; default: `checkstyle-6.10.1-all.jar`)</dt>
<dd><a href="http://docs.oracle.com/javase/8/docs/technotes/tools/windows/classpath.html#sthref10">CLASSPATH</a> to use. Allows for multiple files.</dd>
<dt>g:syntastic_java_checkstyle_conf_file (string; default: `sun_checks.xml`)</dt>
<dd>path to the configuration file for the <a href="http://checkstyle.sourceforge.net/cmdline.html#Command_line_usage"><code>-c</code> option</a>.</dd>
</dl>

## Notes

1. The checker was tested with __checkstyle__ version 5.5.  If you're using
it with version 5.6 or later you should [remove DoubleCheckedLocking][1] from
your configuration file.
2. At the time of this writing, the __checkstyle__ checker doesn't distinguish
between error severity levels.  All messages are treated as errors, regardless
of their severity defined in the __checkstyle__ config file.
3. Add
`let g:syntastic_java_checkstyle_post_args = ['-p', 'path/to/checkstyle.properties']`
to your configuration if you need to use a property file.
4. You probably want to [download][3] the ["fat jar" `checkstyle-*-all.jar`][2]
and point `g:syntastic_java_checkstyle_classpath` to it.  Current builds at
[Maven Central][4] do not package __checkstyles__ with its dependencies.
`g:syntastic_java_checkstyle_classpath` accepts multiple files if you want to
include the __checkstyle__ jar and all of its dependencies.

[0]: http://checkstyle.sourceforge.net/
[1]: http://stackoverflow.com/a/12798807/1658042
[2]: http://checkstyle.sourceforge.net/cmdline.html#Usage_by_Classpath_update
[3]: http://iweb.dl.sourceforge.net/project/checkstyle/checkstyle/
[4]: http://search.maven.org/#search|gav|1|g%3A%22com.puppycrawl.tools%22%20AND%20a%3A%22checkstyle%22

