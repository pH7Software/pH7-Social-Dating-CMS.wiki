*[From xinternetx](https://github.com/pH7Software/pH7-Social-Dating-CMS/issues/109)*

I was getting that error immediately after installing, mod_rewrite was ok and chmod was ok. 

The solution is in the .htaccess file adding a slash [on line 601](https://github.com/pH7Software/pH7-Social-Dating-CMS/blob/ec6f35a04ac02a421b4b67a7c0b8eed3f0d60b4d/.htaccess#L601):

Changing this:
```apache
RewriteRule ^(.*)$ index.php?$1 [L,QSA]
```

for this:
```apache
RewriteRule ^(.*)$ /index.php?$1 [L,QSA]
```
