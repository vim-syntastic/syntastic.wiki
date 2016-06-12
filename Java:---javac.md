# This file is no longer maintained

This file exists only as a historic reference.  Documentation for syntastic
checkers is now included in the manual, please see `:help syntastic-checkers`
in Vim.

- - -

Maintainers:
* Jochen Keil <jochen.keil@gmail.com>
* Dmitry Geurkov <d.geurkov@gmail.com>

## Commands

The following commands are available:

<dl>
<dt>:SyntasticJavacEditClasspath</dt>
<dd>This opens a new window where you can specify a classpath. Individual paths may be specified one per line, or separated by colons <code>:</code> on UNIX, or by semicolons <code>;</code> on Windows.</dd>
<dt>:SyntasticJavacEditConfig</dt>
<dd>This command is relevant only if <code>g:syntastic_java_javac_config_file_enabled</code> is set. It opens a buffer where you can specify project-specific options from the list below.  These options will be saved in a file pointed to by <code>g:syntastic_java_javac_config_file</code> (<code>.syntastic_javac_config</code> by default). Set <code>g:syntastic_java_javac_config_file</code> to a full path to use a project-wide configuration file, rather than a file in the current directory.  The settings have to be specified as Vim commands.</dd>
</dl>

## Checker options

<dl>
<dt>g:syntastic_java_javac_executable (string; default: 'javac')</dt>
<dd>Java compiler executable used for checking files.</dd>
<dt>g:syntastic_java_maven_executable (string; default: 'mvn')</dt>
<dd>Maven executable used for loading <b>maven</b> project classpath.</dd>
<dt>g:syntastic_java_javac_options (string; default: '-Xlint')</dt>
<dd>Options for <b>javac</b>.</dd>
<dt>g:syntastic_java_javac_classpath (string; default: '')</dt>
<dd>Classpath.  It can be changed by running the <code>SyntasticJavacEditClasspath</code> command.</dd>
<dt>g:syntastic_java_javac_delete_output (boolean; default: 1)</dt>
<dd>When set the checker will delete the <code>.class</code> files created by <b>javac</b>.</dd>
<dt>g:syntastic_java_javac_autoload_maven_classpath (boolean; default: 1)</dt>
<dd>If enabled and a file <code>pom.xml</code> is found in the current working directory, <b>maven</b> is used to load classpath.</dd>
<dt>g:syntastic_java_javac_config_file (string; default: '.syntastic_javac_config')</dt>
<dd>Path to the configuration file used by <b>javac</b>. As usual, if a filename is specified rather than a full path, the file is created and looked for in the current directory.</dd>
<dt>g:syntastic_java_javac_config_file_enabled (boolean; default: 0)</dt>
<dd>When enabled, the classpath is written to the file pointed to by <code>g:syntastic_java_javac_config_file</code>. The file is created as needed.  You can edit this file with the <code>:SyntasticJavacEditClasspath</code> command.  The change will take effect next time you run the checker.</dd>
<dt>g:syntastic_java_javac_custom_classpath_command (string; default: '')</dt>
<dd>When specified will execute a custom command to get a classpath.  The command classpath output can be in traditional Java form, or specified on separate lines.  <code>%FILE_PATH%</code>, <code>%FILE_NAME%</code>, and <code>%FILE_DIR%</code> are expanded to the current file's full path, filename, and base directory respectively, all of them escaped for use in a shell command.</dd>
</dl>

## Using Ant

When using [ant][0] you can have a custom build target (named for example
`'path'`) that will output your project's classpath. You can then use
`:SyntasticJavacEditConfig` and add the following line to use it with `javac`
checker:
```vim
let g:syntastic_java_javac_custom_classpath_command =
    \ "ant -q path | grep echo | cut -f2- -d] | tr -d ' ' | tr ':' '\n'"
```

## Using Gradle

For [Gradle][1] projects you might consider using [gradle-syntastic-plugin][2].
This will write the relevant classpath to a `.syntastic_javac_config` file.

[0]: http://ant.apache.org/
[1]: http://gradle.org/
[2]: https://github.com/Scuilion/gradle-syntastic-plugin

