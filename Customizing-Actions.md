---

####As of Mal4s version 1.1.0

These command line arguments were added:
```
--disable-exec
--disable-browser
```
Users can use the above arguments to disable execution of the browser command and any system commands configured in the [text] section of the config file (which is auto matched to file names).  This is recommended if you are using a text config (or any config) provided by an untrusted source.

####Config settings
```
[gource]
disable-exec=true
disable-browser=true
browser-command=/usr/bin/firefox
[text]
browser-url=http://example.com/?d=${n1}
mouseclick-action=#!${browser} 'http://www.google.com/search?client=ubuntu&channel=fs&q=${plotter}&ie=utf-8&oe=utf-8'
f5-action=#>mal4s-out.html <a href="example.com/?d=${host}">${plotter}</a>
f7-action=#>/home/ubuntu/hostlist.txt ${host}
f9-action=#!echo 'The possibilities are endless!'
```
The above values are examples and the possibilities are actually endless.

`[gource]` settings are not read from the text config.

`[text]` settings are read from the text config, and if there is no text config file, from the `[text]` section of the main config file.

###Action: Command execution

To execute a command, begin the action with `#!COMMAND` where COMMAND is the command you wish to execute.  Using a complete path to the executable is the best (safest) practice.  Mal4s will perform [field substitution](Hover-box-text-formatting) as it does for key-format and hover-line-NUM to format the command.  The `#!${browser}` command can be used to reference the browser set in the [gource] section from the main config file.

If `browser-command` is not set or `disable-browser` is set, the action will not execute.  Commands other than `#!${browser}` will not execute if `disable-exec` is set (note that disable-exec will not disable the browser command).

###Output text to file

To output text to file, begin the action with `#>pathto/file.ext`.  If the file does not exist, it will be created, if it does, it will be appended to.  Spaces are not permitted in file names or path.

Mal4s stops reading the file name at the first space after `#>`, so failure to follow the no spaces in path or filename rule will result in the file name being wrong.  `#>C:\Program Files\test.out Text` would result in a file being created (or appended to) name C:\Program with `Files\test.out Text` in it.  Note, even if you properly quoted the path and file name, it would still not have the intended result.

The output text is formatted with [field substitution](Hover-box-text-formatting) the same as key-format and hover-line-NUM.