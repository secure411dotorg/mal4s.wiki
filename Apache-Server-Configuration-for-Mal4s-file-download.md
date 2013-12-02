`vi /etc/apache2/mods-available/mime.conf`

Add a line like this:

`AddType text/mal4s .mal4s`

Reload or restart apache2 (have to test which because I was having caching issues):

```
/etc/apache2# /etc/init.d/apache2 reload
 * Reloading web server config apache2
   ...done.

/etc/apache2# /etc/init.d/apache2 restart
 * Restarting web server apache2
 ... waiting ..........   ...done.
```