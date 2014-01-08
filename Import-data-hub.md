***
[Streaming Live Views into mal4s](Streaming-Live-Views-into-mal4s) Send continuously updated data to a lobby or common area Mal4s monitor display.

***
####Opening mal4s files automatically or by downloading

Ideally when you are looking at some Internet domain name or netblock data on a web page you can just click on the data and instantly have it displayed in the mal4s. (You can do this right now with Mac and Ubuntu with Firefox or Chrome.)

[Open .mal4s files automatically: Mac](https://github.com/secure411dotorg/mal4s/wiki/Open-.mal4s-files-automatically:-Mac)

[Open .mal4s files automatically: Ubuntu](https://github.com/secure411dotorg/mal4s/wiki/Open-.mal4s-files-automatically:-Ubuntu)

####Formatting data for mal4s

If you have a pre-formatted data file, send it into Mal4s using STDIN, such as:

`cat myfile.txt|mal4s`

You can also open the file like this now too:

`mal4s myfile.txt`

If you are not working with data that someone else has pre-formatted for Mal4s, what follows are the details of the input file format expected. 

You can add extra fields and customize the display of the fields in the hover text box with custom labels. Mal4s isn't limited to displaying data about Internet hosts and malware - feel free to try it with any type of hierarchal data. 

***

####Do you have data you'd like to have magically formatted for Mal4s?

Here are a few options for painless formatting:

* Our service that converts a pasted list of domains into a *.mal4s file

* Our service that accepts pcaps (packet capture files) and automatically extracts the network activity, formatting it for the httmp.conf and dnsm.conf. Files named with an MD5 hash will be looked up for malware type.

* Post a sample of your data as a [github gist](https://gist.github.com) and then share the link to your gist with us in an [issue](https://github.com/secure411dotorg/mal4s/issues) for community help.

* Subscribe to a custom Amazon ec2 instance with Mal4s data processing built in

* Hire us to write a custom parser and data gathering script to turn your live data into a Mal4s display

Send email to data at dissectcyber dot com to request access to automated parsing of your data.

*** 

####Format of custom input file:

####FIXME this section needs updating to include the newest Mal4s features and sample config file definitions such as newns.conf (new name servers example), httpm.conf and dnsm.conf (malware network activity displays).

#####newns
`1388892986|BIGROCK SOLUTIONS LIMITED|A|arin/US/198/56/238/61/NS1.COOLRINGSONLINE.COM~NS2.COOLRINGSONLINE.COM/Enzu Inc/NS2.COOLRINGSONLINE.COM|C638EE|us|18978|subpoena.coolringsonline.com|BIGROCK SOLUTIONS LIMITED|2006-07-18|OK`

####httpm
`1386850224|Troj~Bckdr-RAK|A|ripencc/PT/195/22/26/231/ns1.csof.net/ClaraNET LTD/uupqgmlru.net|C3161A|pt|8426|anubisnetworks.com|GODADDY.COM LLC|2013-12-03|80 GET|200 OK|[SLASH]||39cce9206bf0724188fee82efb7d4388`

####dnsm
`1386849853|DomainIQ pay-per install|A|arin/US/4/2/2/3/ns5.tguhost.com/Level 3 Communications/staticrr.paleokits.net|C8C8C8|us|3356|c.resolvers.level3.net|SOLUCIONES CORPORATIVAS IPSLU|2011-06-03|53|A|NOERROR|staticrr.tgusrv.com,85.12.8.28|3b1369b3b02b81e0609444d7a2c4e5fa`

####NEEDS UPDATING BELOW HERE TO MATCH NEW FEATURES:

`EPOCH|REGISTRAR|A|RIR/COUNTRY/1/2/3/4/REGISTRATION DATE/REGISTRAR/example.com|HEXCOLOR|USERIMAGE|COUNTRYNNASNNN|NONBRANCHING2`

The last two are optional.

#####Example:

`1369141249|GoDaddy.com LLC R171-LRMS|A|apnic/JP/106/187/94/116/2012-04-11/GoDaddy.com LLC R171-LRMS/vyqhdtnsfrie.info|6ABB5E|jp|JP2516`

#####Detailed explanation of fields:

######EPOCH

A timestamp representing the number of seconds since the year 1970. Here the value controls the speed and chronology of how the display of your clusters progresses. Don't use timestamps that are years apart unless you are skipping dead space in the configuration variables. At present we just increment the datalines so the EPOCH is unique on which one and controls the sort order.

######REGISTRAR ${plotter}

The domain name registrar company

######A

This field may be used to Add, Delete, or Modify the dot on the screen for this host. We presently always set it to A for Add.

######RIR  ${b1}

Regional Internet Registry such as arin, ripe, apnic, afrinic, lacnic etc. This needs to be the RIR for the netblock where the IP address of the host is pointed.

This is the first branching field and is displayed in ${6}.  Branching fields are ${6}+.

######COUNTRY  ${b2}

Two letter country code for the netblock where the IP address of the host is pointed.

######1/2/3/4  ${b3} ${b4} ${b5} ${b6}

The octets of an IPv4 address separated by forward slashes instead of dots, or try your preferred IPv6 format here. Bear in mind that each forward slash creates a branch on the tree, and that hosts on the same branch cluster together.

######REGISTRATION DATE  ${b7}

The registration date of the Internet domain name.

######REGISTRAR   

The registrar name for the Internet domain name is repeated here. Without the placement here in the forward slash separated path data, there would be no clustering / gathering / branching by registrar.

######example.com  ${host}

The domain name appears as a colored ball.

######HEXCOLOR

The HEXCOLOR is like any other RGB hex color, just like the colors used in HTML. Don't put a hash # in front of the 6 digits. 

Here's how we produce the colors in bash shell scripts for IPv4 addresses:

```
COLOR1=`echo "obase=16; ${OCTET1}"|bc`
COLOR2=`echo "obase=16; ${OCTET2}"|bc`
COLOR3=`echo "obase=16; ${OCTET3}"|bc`

######USERIMAGENAME

This is an image name without the extension to attempt to match to the registrar.  If the file exists in the user-image-dir then it will be used instead of the default.

```
######COUNTRYNNASNNN / NONBRANCHING1  ${n1}

Anything in this field will be tracked in the key with a count of all matching entries. The 2 letter country code repeated, followed by the Autonomous System Number for the IP address. Although country code and ASN do not have a direct relationship to each other, people do seem to find it useful to get a handle on both pieces of info with a count.  Mal4s is now capable of parsing an unlimited number of non-branching fields after the plotter image name.  Each field is separated by a `|` symbol.

See [formatting hover text](Hover-box-text-formatting) to display any data you wish to see in the hover text.

####Obtaining RIR, Country Code and ASN

On Ubuntu:

apt-get install cpanminus

cpanm Net::Abuse::Utils

cpanm AutoLoader

(This doc is in progress, need to add the simplified script here to gather info from Net::Abuse::Utils for mal4s)

####Captions on timeline

Format caption files with an epoch timestamp as the first field and the desired caption as the second. The delimiter must be a pipe symbol `|`. The epoch timestamp determines when the caption will appear. Captions will build up on the screen unless the caption time to display expires prior to the appearance of the next caption.

A simple way to try out captions is to copy the first 2 fields of a *.mal4s file to a *.captions file:

`cut -d"|" -f1,2 sample--newns.mal4s > test.captions`

`mal4s --caption-file test.captions`

Caption configuration settings are detailed in the [Mal4s configuration file wiki page here](Mal4s-Configuration-Files).

http://code.google.com/p/gource/wiki/Captions
