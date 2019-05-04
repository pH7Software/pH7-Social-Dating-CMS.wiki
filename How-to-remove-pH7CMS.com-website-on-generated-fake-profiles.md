*From pH7Builder v14.0.0 to pH7Builder 15.1.0, the "https://ph7cms.com" website is automatically added to the generated fake profiles as a dummy (sample) data.*

**If you wish to get rid of it,**
* You can edit the generated profiles easily (from Admin -> User/Admin -> Users -> Browse) and change/remove the website on the generated profiles
OR
* You can comment [this highlighted L159 line](https://github.com/pH7Software/pH7-Social-Dating-CMS/blob/c7bf9c0747f4b11cc10e62619dac6dcf0980b826/_protected/app/system/modules/admin123/forms/processing/AddFakeProfilesFormProcess.php#L159) in [_protected/app/system/modules/admin123/forms/processing/AddFakeProfilesFormProcess.php](https://github.com/pH7Software/pH7-Social-Dating-CMS/blob/master/_protected/app/system/modules/admin123/forms/processing/AddFakeProfilesFormProcess.php) file. 

P.S. Commenting a PHP line literally means adding `//` at the beginning of the line. More info: https://www.php.net/manual/en/language.basic-syntax.comments.php