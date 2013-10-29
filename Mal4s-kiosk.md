####On the machine that is generating logs and data:

`stdbuf -oL -eL tail -f -n1000 yourfile.mal4s |stdbuf -oL -eL grep -v '//'|nc 1.2.3.4 20000`

Replace the -n1000 in tail above with your preferred number. The IP shown 1.2.3.4 is an example and must be replaced with the public IP of your display kiosk network.

####Access Control List (ACL) for your kiosk

Create an ACL file on your kiosk display machine containing the IPs of the remote machines generating logs and data which you wish to allow to post into your kiosk display machine. Name the file such as mal4s.acl, with contents such as:

```bash
# Comments
ALL: 1.2.3.4/32: ALLOW
ALL: 1.2.3.5/32: ALLOW
ALL: ALL: DENY 
```

Save the file in the path where you will be placing the mal4s configuration files such as /opt/mal4s

####On Mac with display connected:

Install socat (a more featureful, stable, robust alternative to the built in netcat);
`brew install socat`

If you don't have brew, it is easy to get: http://homebrew.sh and far less hassle than macports.

Set up a socat listener on a high port (and configure your router to forward that port to the kiosk machine):
`socat -u TCP4-LISTEN:20000,allow-table=mal4s.acl,reuseaddr,fork OPEN:/Users/youruser/mal4s/pipen2mal4s,creat,append`

Pipe a tail of the data file into mal4s:
`script -q /dev/null tail -n3 -Ff pipen2mal4s|mal4s --load-config dissect.conf`

####Or Ubuntu with display connected:

Install socat (a more featureful, stable, robust alternative to the built in netcat);
`apt-get install socat`

Set up a socat listener on a high port (and configure your router to forward that port to the kiosk machine):
`socat -u TCP4-LISTEN:20000,allow-table=mal4s.acl,reuseaddr,fork OPEN:/Users/youruser/mal4s/pipen2mal4s,creat,append`

Pipe a tail of the data file into mal4s:
`script -qc /dev/null tail -n3 -Ff pipen2mal4s|mal4s --load-config dissect.conf`

####Why line buffered?

Without line buffering and other efforts above to avoid buffering, the data lines are held back for at least 4K chunks, creating lengthy boring waits to the live display. Worse, the lines get cut off in the middle, providing an incomplete data input line. Line buffering causes the data to flow as it becomes available, and only in complete lines.

#### Why socat?

socat also provides ACL based security to prevent connections from IPs other than your log data source machine. While you may also have firewalling available by other means, socat still offers additional advantages over netcat for long running applications such as this kiosk.
