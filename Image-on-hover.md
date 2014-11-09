####Quick Start:

Add to your main config file such as mal4s-local.conf:

```
# host-image-dir activates the feature
host-image-dir=/path2/images/
# The max size is configurable in pixels or percentage
# use an integer for pixels or append % for percent
# defaults to 25% of the window
#host-image-max-size=25%
#host-image-max-size=25%x150
#host-image-max-size=25%x15%
```

Add to your text config file such as newns.conf:

```
# Hover text position, see notes on positioning below
hover-position=lower-left
# Image position
host-image-position=upper-right
# Default is plotter-image
host-image-field=b8
```
Where b8 is the field could be n3 or any other field name for which a matching image file exists in the host-image-dir location. If the field contains "mx-flag" then the image name could be mx-flag.png, mx-flag.jpg, or mx-flag.jpeg.

---

###Details about Image on Hover

There is an experimental feature available since version 1.2.5 allowing the user to display an image in addition to the hover text when hovering over a host (the round orb or leaf if you prefer).

To activate the feature, you need only specify `--host-image-dir DIR` on the command line or add `host-image-dir=DIR` in the main config file.

The image name comes from the field specified by `host-image-field=FIELD` in the text config or may be specified at the command line with `--host-image-field FIELD`.  The command line argument will override the config file.  There is a default of plotter-image if this option is not specified. Supported extensions are .png, .jpg, and .jpeg.

*NOTE:* The image field must not contain the extension.  So for `example.png`, the field value would be `example`.  If the directory of images contains `example.png` and `example.jpg`, only one of the images will be used.

For a full explanation of the fields and their addresses, see [Description of mal4s file fields](Description-of-mal4s-file-fields)
```
[text]
host-image-field=plotter-image
#host-image-field=plotter
#host-image-field=host
#host-image-field=n1
#host-image-field=b4
#host-image-field=tld
```
####Position of image and text
The hover-position and host-image-position are also configureable in the text section.  Specifying the option at the command line will override the text config.

`hover-position` changes the default location for the host-image-position.  The default for `host-image-position` is upper-right.
<TABLE>
<TR><TD><B>Text position</B></TD><TD><B>Image postion</B></TD></TR>
<TR><TD>mouse</TD><TD>(No change)</TD></TR>
<TR><TD>upper-right</TD><TD>lower-right</TD></TR>
<TR><TD>upper-left</TD><TD>lower-left</TD></TR>
<TR><TD>lower-right</TD><TD>upper-right</TD></TR>
<TR><TD>lower-left</TD><TD>upper-left</TD></TR>
</TABLE>

*NOTE:* If you override hover-position at the command line, the option will also set the host-image-position as shown in the table above, even when the host-image-position is set in the text config.  The host-image-positon must also be set at the command line if that is not the desired result.

```
hover-position=mouse
#hover-position=upper-right
#hover-position=lower-left
#hover-position=upper-left
#hover-position=lower-right
host-image-position=upper-right
#host-image-position=lower-left
#host-image-position=upper-left
#host-image-position=lower-right
```
####Image size
Size may be specified in pixels or in percent of width or height (independently).  When one value is specified, the value applies to both widht and height.  x or X are used to separate width and height.  Values may be specified in the main config file or on the command line.  The percentage refers to the window size and not the original image size.
```
#Percent of display width and height
host-image-max-size=25%
#100x100 pixels
#host-image-max-size=100
#120 pixels wide by 15% height
#host-image-max-size=120x15%
```
