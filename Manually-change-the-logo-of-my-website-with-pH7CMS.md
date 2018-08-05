# Manually change the logo of my website

When the auto image resizing doesn't fit with your logo (*when uploading it through Admin -> Setting -> Logo*) or if for some other reason, you want to manually upload the logo for your website,

You can do so, by replacing `logo.png` file to yours in `templates/themes/base/img/logo.png` (if you use another template than `base` one, please change the path to the correct template you are currently using. ie `templates/themes/zendate/img/logo.png` for the `zendate` template).

Then, you will need to clear the [Static Cache](https://ph7cms.com/doc/en/how-to-clear-caches) (Admin Panel -> Tool -> Caches -> Caches Manager).

Finally, you might also have to clear your browser's cache if it still caches the previous image.

P.S. Your logo size should be around 50x40px (50px for width and 40px for height).