---

See also [Formatting the key](Key-Formatting)

######Field identifiers
Example line: 
`1369141249|GoDaddy.com LLC R171-LRMS|A|apnic/JP/106/187/94/116/2012-04-11/GoDaddy.com LLC R171-LRMS/vyqhdtnsfrie.info|6ABB5E|jp|JP2516`
* ${plotter} - The plotter name.  This is the image that shoots the green lasers as it is plotting new round balls.  In the example line, this is the first `GoDaddy.com LLC R171-LRMS`.
* ${host} - The host name.  `vyqhdtnsfrie.info`
* ${tld} - From the example line: `info`
* ${bNUM} - The branch names.  In the branching field, `apnic` would be `${b1}` and `GoDaddy.com LLC R171-LRMS` would be `${b8}`
* ${nNUM} - Non-branching fields:  In the example we have only one non-branching field.  `${n1}` would display `JP2516`.

######Formatting the lines
In the config file, which can be specified through the command line argument `--load-config FILE`, under the [gource] section of the config file, `hover-line-NUM=FORMAT` will define the hover text format.

```
[gource]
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