`vi /etc/apache2/mods-available/mime.conf`

Add a line like this:

`AddType text/mal4s .mal4s`

Reload apache2 config:

```
/etc/apache2# /etc/init.d/apache2 reload
 * Reloading web server config apache2
   ...done.
```