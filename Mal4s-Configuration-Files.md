---

Mal4s uses two config files, one which has the settings specific to your own computer and the other which will change for various types of *.mal4s data files.

Mal4s will try to find default config files and will try to guess the name of the config files based on the name of the data file if possible. A data input file named anything--httpm.mal4s indicates for Mal4s to look for a text configuration file named httpm.conf, for example.

`mal4s --text-config-dir ~/Downloads` will help Mal4s to find your text config files automatically, for example if you are downloading them along with a data file into your Downloads dir. Another common place to keep text config files is /opt/mal4s.

You can optionally specify one or both config file names on the command line when you start Mal4s, such as:

`mal4s --load-config /opt/mal4s/dissect.conf --load-text-config /opt/mal4s/httpm.conf 2014-01-01--httpm.conf`

####--load-config dissect.conf

The main config file could be named anything - for ease of referring to it we'll call it dissect.conf. The first thing you may wish to customize is the viewport resolution for the size of your screen:

```
[display]
#viewport=1024x768
#viewport=1200x960
viewport=1920x1280
```

I use # at the start of lines that I want to comment out for no effect. By leaving several common screen resolutions in place, I can quickly switch for situations where I attach to an external monitor such as a projector.

The rest of the options which must be in the main config file are in a section headed `[gource]`

```
[gource]
# Expect data on STDIN if no file is specified on command line
path=-
# Path to images of any kind whose name plus ".png" will exactly match the "n1" field
# For example put a set of png files named for two letter country codes in the dir
plotter-image-dir=/opt/mal4s/flags
# To prevent custom commands from executing external programs set to true
disable-exec=false
# To prevent opening a browser from within Mal4s set to true
disable-browser=false
# To take a screenshot and exit after awhile at end of data, uncomment
#screenshot-at-end=true
# You will want stop-at-end=true - otherwise the display shrinks and folds up to nothing
stop-at-end=true
# Controls the amount of white fog by the lines and balls
bloom-intensity=.025
# Display and timing controls - probably already optimal for Mal4s
disable-auto-rotate=false
camera-mode=overview
file-idle-time=0
auto-skip-seconds=1
key=true
background-image=/opt/mal4s/dissectcyber.png
title=Get tools and data at https://DissectCyber.com
```

Some additional esoteric settings probably not needed by most Mal4s users can be found by reading about "[gource](https://code.google.com/p/gource/wiki/Controls)", the program for data visualization of version control logs.

####--load-text-config newns.conf

Included in the data/ dir of mal4s is a sample text config file named newns.conf as well as more sample text config files such as httpm.conf and dnsm.conf.

The main purpose of a text config file is to control how imported data fields display on screen when hovering the mouse over a particular ball.

######Non-displayable Fields:

A few of the fields are required by the original gource platform that Mal4s is based on, such as:
* first field: epoch time stamp which controls display sequence / timing
* third field: A(dd), M(odify) or D(elete)
* fifth field: which is an RGB color instruction for the individual ball 

The fields mentioned above are not addressable or displayable.

######Displayable Field Identifiers

Pipe symbols `|` delimit all fields except the "branching" field which is delimited by forward slash `/`. Branching fields are what creates a new branching off of the diagram. 

Let's say your main category is continents, roughly ARIN, RIPE, APNIC, LACNIC, AFRINIC for Internet hosts. All data branches off initially from a central point on one of those 5 branches. If your next branching category is the country, a new branch is created for each country represented in the data.

Each additional `/` separating data elements will cause another category level of branching. The end of branching activity is reached when you hit the next pipe symbol `|`.

Branching control fields are prefaced by a `b`; non-branching control fields are prefaced by an `n`.

A few fields have names, such as `plotter`, `host`, and `tld`. We tried to keep the names generic since Mal4s could be used to display things other than Internet hosts - however given how handy it is for Internet hosts, here we are with features and names related to Internet domain name syntax.

Example line: 
`1369141249|GoDaddy.com LLC R171-LRMS|A|apnic/JP/106/187/94/116/2012-04-11/GoDaddy.com LLC R171-LRMS/vyqhdtnsfrie.info|6ABB5E|jp|JP2516`
* ${plotter} - The plotter name.  This is the image that shoots the green lasers as it is plotting new round balls.  In the example line, this is the first `GoDaddy.com LLC R171-LRMS`.
* ${host} - The host name.  `vyqhdtnsfrie.info`
* ${tld} - From the example line: `info`
* ${bNUM} - The branch names.  In the branching field, `apnic` would be `${b1}` and `GoDaddy.com LLC R171-LRMS` would be `${b8}`
* ${nNUM} - Non-branching fields:  In the example we have only one non-branching field.  `${n1}` would display `JP2516`.

######Formatting the lines
In the config file, which can be specified through the command line argument `--load-config FILE`, under the [text] section of the config file, `hover-line-NUM=FORMAT` will define the hover text format.

```
[text]
hover-unset-field=(No Data)
hover-line-1=${plotter} (registrar)
hover-line-2=${host}
hover-line-3=
hover-line-4=${b3}.${b4}.${b5}.${b6}
hover-line-5=${n1}
hover-line-6=${n2}
```

With the above config, the example line would display this on hover:
```
GoDaddy.com LLC R171-LRMS (registrar)
vyqhdtnsfrie.info

106.187.94.116
JP2516
(No Data)
```
Mal4s supports a maximum of 16 hover lines.  You must specify each line from 1 to the desired number of lines.  No line number can be skipped.  `hover-unset-field=TEXT` will replace any field that is out of the range of the data supplied to it with `TEXT`.  In the example above, `${n2}` is not filled in for that log entry, therefore it was replaced with `(No Data)`.

####Legend aka Key Field Counts:
---

By default a legend with counts displays on the left side of the screen. The field(s) to aggregate in the count are set using the `key-format` under the `[text]` section, normally located in the text config file.

```
[text]
key-format=${b2}${n1} ${tld}
key-width=130
```

With the above settings the legend will display the 2nd branching field (such as the two letter country code), next to the 1st non-branching field (such as the AS number), a space, and the TLD of the host.

You can adjust the width of the key with `key-width`.  Key width should be an integer representing the desired width in pixels for the left hand legend display.

![mal4s-sample](https://f.cloud.github.com/assets/655557/1850188/621dfef8-76c8-11e3-8050-2b1c7b59a801.png)