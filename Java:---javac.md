Maintainers:
* Jochen Keil <jochen.keil@gmail.com>
* Dmitry Geurkov <d.geurkov@gmail.com>

## Configuration

This plugin runs javac in the same process as vim, blocking the user interface for usually at least a few seconds. For this reason you might want to consider running it in passive mode like so:

<code>
let g:syntastic_mode_map = {
    \ "mode": "active",
    \ "active_filetypes": [],
    \ "passive_filetypes": ["java"] }
</code

## Commands

The following commands are available:

<dl>
<dt>SyntasticJavacEditClasspath</dt>
<dd>This opens a new window where you can specify a classpath. Individual paths may be specified one per line, or separated by colons <code>:</code> on UNIX, or by semicolons <code>;</code> on Windows.</dd>
<dt>SyntasticJavacEditConfig</dt>
<dd>This command is only relevant if <code>g:syntastic_java_javac_config_file_enabled</code> is set. It opens a buffer where you can specify project-specific options from the list below.  These options will be saved in a file pointed to by <code>g:syntastic_java_javac_config_file</code> (<code>.syntastic_javac_config</code> by default). The settings have to be specified in VimL language.</dd>
</dl>

## Checker options

<dl>
<dt>g:syntastic_java_javac_executable (Default: 'javac')</dt>
<dd>Java compiler executable used for checking file</dd>
<dt>g:syntastic_java_maven_executable (Default: 'mvn')</dt>
<dd>Maven executable used for loading <b>maven</b> project classpath</dd>
<dt>g:syntastic_java_javac_options (Default: '-Xlint')</dt>
<dd><b>javac</b> options</dd>
<dt>g:syntastic_java_javac_classpath (Default: '')</dt>
<dd><b>javac</b> classpath; it can be changed by running the <code>SyntasticJavacEditClasspath</code> command</dd>
<dt>g:syntastic_java_javac_delete_output (Default: 1)</dt>
<dd>if set, the checker will delete the <code>.class</code> file created by <b>javac</b></dd>
<dt>g:syntastic_java_javac_autoload_maven_classpath (Default: 1)</dt>
<dd>if enabled, and a file <code>pom.xml</code> is found in the current working directory, <b>maven</b> is used to load Maven project's classpath</dd>
<dt>g:syntastic_java_javac_config_file_enabled (Default: 0)</dt>
<dd>if enabled, a file <code>.syntastic_javac_config</code> containing the classpath is created in the current working directory; you can edit this file using the <code>SyntasticJavacEditClasspath</code> command; the change will take effect next time you run the checker in the current directory</dd>
<dt>g:syntastic_java_javac_config_file (Default: '.syntastic_javac_config')</dt>
<dd>name of the configuration file used by <b>javac</b> (you probably don't need to change this)</dd>
<dt>g:syntastic_java_javac_custom_classpath_command (Default: '')</dt>
<dd>when specified will execute a custom command to get a classpath; the command classpath output can
be in traditional Java form, or specified on separate lines; `%FILE_PATH%`, `%FILE_NAME%`, and `%FILE_DIR%` are expanded to the current file's full path, filename, and base directory respectively, all of them escaped for use in a shell command.</dd>
</dl>

## Using Ant

When using [ant][0], you can have a custom build target (named for example
`'path'`) that will output your project's classpath. You can then use
`:SyntasticJavacEditConfig` and add the following line to use it with `javac`
checker:
```vim
let g:syntastic_java_javac_custom_classpath_command =
    \ "ant -q path | grep echo | cut -f2- -d] | tr -d ' ' | tr ':' '\n'"
```

## Using Gradle

With [Gradle][1] projects where the default <code>java</code> plugin is used,
you can apply [gradle-syntastic-plugin][2].  This will output the classpath to
a `.syntastic_javac_config` file.

[0]: http://ant.apache.org/
[1]: http://gradle.org/
[2]: https://github.com/Scuilion/gradle-syntastic-plugin
