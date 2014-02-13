---

####Install GNU Core Utilities

[Download and install GNU Core Utils](http://gnuwin32.sourceforge.net/downlinks/coreutils.php)

It is recommended that you change the install path of the core utilities to `C:\GnuWin32` instead of `C:\Program Files\GnuWin32` to make it easier to add them to the path.

After you successfully install the core utils, open the start menu and right click on Computer and click properties.

![](StartComputerProperties.png)

Then click `Advanced system settings`

![](ComputerProperties.png)

Open Environment Variables

![](AdvancedSystemProperties.png)

Click Path under System Variables and Edit.

![](EditPath.png)

Add `;C:\GnuWin32\bin` to the end of the path.

![](Path.png)

Click OK.

[Download the MD5](https://service.dissectcyber.com/mal4s/Mal4s-1.2.1.md5)

Firefox->Save as->Downloads

![](SaveAs.png)

![](SaveAs2.png)

####Verify the md5

Open the start menu, click Computer.  Then select Downloads with a left click.  While holding the shift button on your keyboard, right click on Downloads and select `Open command window here`

![](OpenCommandPrompt.png)

Then type `md5sum -c Mal4s-1.2.1.md5` at the command prompt.

![](Md5Success.png)

