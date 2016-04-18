If you paid a valid license key for pH7CMS (available at http://ph7cms.com/pro) and added it in Admin Panel -> Settings -> License, you will be able to remove the randon left link located in the footer.

To do so, please edit `templates/themes/base/tpl/layout.tpl`, and remove `{{ $design->smartLink() }}` (https://github.com/pH7Software/pH7-Social-Dating-CMS/blob/master/templates/themes/base/tpl/layout.tpl#L164)

That's all! :smiley:

If you have any questions or problems, please contact the ticket support and we'll do it for you.
