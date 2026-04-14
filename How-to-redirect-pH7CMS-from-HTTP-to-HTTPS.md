1. To redirect your website automatically to https, please uncomment these tow lines [.htaccess#L664-L665](https://github.com/pH7Software/pH7-Social-Dating-CMS/blob/8c5b675d22e4a4abe8cf3583abd206e38a31db3a/.htaccess#L664-L665)
    
    NOTE: Uncomment means to remove the hash `#` ([number sign](https://en.wikipedia.org/wiki/Number_sign)), which starts the line.
    So, line 664 to line 665 should look like:
    ```
    RewriteCond %{SERVER_PORT} 80
    RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]
    ```

2. Go to your admin panel and [clear all caches](https://ph7builder.com/doc/en/how-to-clear-caches) (Admin -> Tool -> Caches -> Caches Manager). To make sure all assets are OK with the new URL.


P.S. If you have any issues, please ask your web hosting company, or see if there is an option for doing it in your web hosting control panel (such as cPanel or Plesk).