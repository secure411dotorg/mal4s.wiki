---

####To disable Mal4s config files from executing external programs

These command line arguments were added:
```
--disable-exec
--disable-browser
```
UPDATE: The disable options above are still available, but are now the default setting.  To enable, use enable-exec/enable-browser instead.

Users can use the above arguments to disable execution of the browser command and any system commands configured in the [text] section of the config file (which is auto matched to file names).  This is recommended if you are using a config file provided by an untrusted source.

####Config settings
```
[gource]
enable-exec=true
enable-browser=true
disable-exec=true
disable-browser=true
# Mac browsers
browser-command=open -a Safari
#browser-command=open -a Firefox
#browser-command=open -a "Google Chrome"

[text]
browser-url=http://example.com/?d=${n1}
mouseclick-action=#!${browser} 'http://www.google.com/search?client=ubuntu&channel=fs&q=${plotter}&ie=utf-8&oe=utf-8'
f5-action=#>mal4s-out.html <a href="example.com/?d=${host}">${plotter}</a>
f7-action=#>/home/ubuntu/hostlist.txt ${host}
f9-action=#!echo 'The possibilities are endless!'
```
NOTE: The command in f9-action, "echo", will be executed, but not display the output, "The possibilities are endless!", to the screen as it logically should.  The output is displayed in a subshell that is not attached to your terminal.  This can be fixed by redirecting the output to file or another program.  If you are using MacOSX, try `#!echo 'The possibilities are endless!' | open -fFn`  The standard output of any command must be redirected to see it.

`[gource]` section settings are expected to be found in the main config file such as mal4s.conf, normally referenced on the command line like `--load-config mal4s.conf`. `[gource]` section settings will be ignored if they are placed in the text config file which is normally referenced on the command line like `--load-text-config newns.conf`
 
`[text]` settings are read from the text config, and if there is no text config file, from the `[text]` section of the main config file.

###Action: Command execution

To execute a command, begin the action with `#!COMMAND` where COMMAND is the command you wish to execute.  Using a complete path to the executable is the best (safest) practice.  Mal4s will perform [field substitution](Hover-box-text-formatting) as it does for key-format and hover-line-NUM to format the command.  The `#!${browser}` command can be used to reference the browser set in the [gource] section from the main config file.

If `browser-command` is not set or `disable-browser` is set, the action will not execute.  Commands other than `#!${browser}` will not execute if `disable-exec` is set (note that disable-exec will not disable the browser command).

###Append text to file

To append text to file, begin the action with `#>pathto/file.ext`.  If the file does not exist, it will be created, if it does, it will be appended to.  Spaces are not permitted in file names or path.

Mal4s stops reading the file name at the first space after `#>`, so failure to follow the no spaces in path or filename rule will result in the file name being wrong.  `#>C:\Program Files\test.out Text` would result in a file being created (or appended to) name C:\Program with `Files\test.out Text` in it.  Note, even if you properly quoted the path and file name, it would still not have the intended result.

The output text is formatted with field substitution the same as key-format and hover text.

See [Description of mal4s file fields](Description-of-mal4s-file-fields).