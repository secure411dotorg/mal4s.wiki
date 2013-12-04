***
[Streaming Live Views into mal4s](Streaming-Live-Views-into-mal4s) Send continuously updated data to a lobby or common area Mal4s monitor display.
***
####Opening mal4s files automatically or by downloading

Ideally when you are looking at some Internet domain name or netblock data on a web page you can just click on the data and instantly have it displayed in the mal4s. (You can do this right now with Mac and Ubuntu with Firefox or Chrome.)

[Open .mal4s files automatically: Mac](https://github.com/secure411dotorg/mal4s/wiki/Open-.mal4s-files-automatically:-Mac)

[Open .mal4s files automatically: Ubuntu](https://github.com/secure411dotorg/mal4s/wiki/Open-.mal4s-files-automatically:-Ubuntu)

####Formatting data for mal4s

If you have a pre-formatted data file, send it into Malicious Host Finder using STDIN, such as:

`cat myfile.txt|mal4s`

You can also open the file like this now too:

`mal4s myfile.txt`

If you are not working with data that someone else has pre-formatted for Malicious Host Finder, what follows are the details of the input file format expected. We have recently added the ability to handle extra fields and customize the display of the fields in the hover text box with custom labels. Documentation below will be updated as soon as the new feature is stable.

####Format of custom input file:

`EPOCH|REGISTRAR|A|RIR/COUNTRY/1/2/3/4/REGISTRATION DATE/REGISTRAR/example.com|HEXCOLOR|USERIMAGE|COUNTRYNNASNNN|NONBRANCHING2|NONBRANCHING3`

The last two are optional.

#####Example:

`1369141249|GoDaddy.com LLC R171-LRMS|A|apnic/JP/106/187/94/116/2012-04-11/GoDaddy.com LLC R171-LRMS/vyqhdtnsfrie.info|6ABB5E|jp|JP2516|`

#####Detailed explanation of fields:

######EPOCH

A timestamp representing the number of seconds since the year 1970. Here the value controls the speed and chronology of how the display of your clusters progresses. Don't use timestamps that are years apart unless you are skipping dead space in the configuration variables. At present we just increment the datalines so the EPOCH is unique on which one and controls the sort order.

######REGISTRAR ${1}

The domain name registrar company

######A

This field may be used to Add, Delete, or Modify the dot on the screen for this host. We presently always set it to A for Add.

######RIR  ${6}

Regional Internet Registry such as arin, ripe, apnic, afrinic, lacnic etc. This needs to be the RIR for the netblock where the IP address of the host is pointed.

This is the first branching field and is displayed in ${6}.  Branching fields are ${6}+.

######COUNTRY  ${7}

Two letter country code for the netblock where the IP address of the host is pointed.

######1/2/3/4  ${8} ${9} ${10} ${11}

The octets of an IPv4 address separated by forward slashes instead of dots, or try your preferred IPv6 format here. Bear in mind that each forward slash creates a branch on the tree, and that hosts on the same branch cluster together.

######REGISTRATION DATE  ${12}

The registration date of the Internet domain name.

######REGISTRAR   

The registrar name for the Internet domain name is repeated here. Without the placement here in the forward slash separated path data, there would be no clustering / gathering / branching by registrar.

######example.com  ${2}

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
######COUNTRYNNASNNN / NONBRANCHING1  ${3}

Anything in this field will be tracked in the key with a count of all matching entries. The 2 letter country code repeated, followed by the Autonomous System Number for the IP address. Although country code and ASN do not have a direct relationship to each other, people do seem to find it useful to get a handle on both pieces of info with a count.  This is also the first non-branching field and must be terminated with a `|`.

######NONBRANCHING2  ${4}

Hover text is now customizable up to 16 lines.  Each line is specified in the config and ${FIELDNUM} is replaced with the corresponding field.  This field must be terminated with a `|`

######NONBRANCHING3  ${5}

This works just like NONBRANCHING2.

```
[gource]
hover-line-1=${1} (registrar)
hover-line-2=${2}
hover-line-3=${8}.${9}.${10}.${11}
hover-line-4=
hover-line-5=${4}
```
Line 3 would appear like an IPv4 address.

####Obtaining RIR, Country Code and ASN

On Ubuntu:

apt-get install cpanminus

cpanm Net::Abuse::Utils

cpanm AutoLoader

(This doc is in progress, need to add the simplified script here to gather info from Net::Abuse::Utils for mal4s)

####As-yet unused feature - captions on timeline

http://code.google.com/p/gource/wiki/Captions