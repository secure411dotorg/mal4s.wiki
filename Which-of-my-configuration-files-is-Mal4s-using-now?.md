---

###Automatic selection of configuration files

`mal4s.conf` is automatically read from `/usr/local/share/mal4s/` (Linux/Mac) or the under the `INSTALLDIR\data\` directory (Windows) directory unless `--load-config PATH2CONFIG` is specified at the command line.  The [text] section of this file is used only when no text config is loaded.

Text config files (only the [text] section is used from this file) are matched to the file name by default.  For example, `mal4s --text-config-dir /opt/mal4s/data/ /opt/mal4s/data/sample--newns.mal4s` will search for `newns.conf` in three directories in this order: working directory, text-config-dir (/opt/mal4s/data/ in this example), and the share directory (data dir in Windows).  The share directory is defined internally at compile time, and may be different depending on installation.  On Mac using homebrew, this location is `/usr/local/Cellar/mal4s/version/share/mal4s/` (symlinked to match Ubuntu) and on Ubuntu it is `/usr/local/share/mal4s/`.

`--load-text-config PATH2CONFIG` bypasses the search paths and attempts to load the configuration only from the path specified.  This is required when using STDIN for the input data as the file name can not read from STDIN.

###Built in defaults
####Text defaults
`hover-replace-unset=` defaults to blank.

`key-format=${n1}`

`key-width=90.0`

`key-off=false`

`hover-line-1=hover-line-1 not configured`

####[gource] defaults (main section)
`wrap-hover-lines=true` 

`truncate-hover-lines=false`

`wrap-max-lines=3`

`hover-line-length=50`

`path=-`

`browser-command=` default empty

`ffp=false`

`hide=hosts,branchnames,progress`

`enable-exec=false` Version 1.2.2+

`enable-browser=false` Version 1.2.2+

`disable-exec=true` Version 1.2.2+

`disable-browser=true` Version 1.2.2+

`stop-on-idle=false`

`screenshot-at-end=false` (true also sets `stop-at-end=true`)

`stop-at-end=false`

`dont-stop=false`

`disable-auto-rotate=false`

`auto_skip_seconds=1.0`

`host-idle-time=0.0`

`time-scale=1.0`

`loop=false`

`logo=` empty by default

`logo-offset=20.0x20.0`

`colour-images=false`

`default-plotter-image=` empty by default
`plotter-image-dir=` empty by default

`camera-mode=overview`

`padding=1.1`

`bloom-multiplier=1.0`

`bloom-intensity=0.025`

`background_colour=000000`

`background-image=PATH_TO/dissectcyber.png`

`title=` empty by default.

`font-size=16`

`branch-colour=FFFFFF`

`font-colour=FFFFFF`

`highlight-colour=FFFFFF`

`selection-colour=FFFFFF` default is `vec3(1.0, 1.0, 0.3f)` unknown HEX translation. 

`elasticity=0.0`

`log-format=mal4s`

`date-format=` default is blank.  Using `hide=date` instead changes animation.

`max-hosts=0` no max by default.

`max-plotter-speed=500.0`

`max-host-lag=5.0`

`plotter-idle-time=3.0`

`plotter-friction=1.0`

`plotter-scale=1.0`

`highlight-all-plotters=false`

`highlight-branches=false`

`caption-file=` blank by default

`caption-duration=10.0`

`caption-size=16`

`caption-offset=0`

`caption-colour=FFFFFF`

`hash-seed=31`

####[display] defaults