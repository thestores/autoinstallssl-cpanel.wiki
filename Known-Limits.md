# Known Limits

- **Meridian theme.** Under Meridian the page opens on its own, in Meridian's fonts, with a *Back to cPanel* link. cPanel 138 gives no Meridian frame to any third-party page (its extensions can only add cards). When a later cPanel offers one, the plugin uses it without an update.
- **No reseller overview.** A WHM reseller without all privileges has no overview of their accounts' certificates. Root sees all of them.
- **Languages.** English and French only; other languages show English. See [Languages](Languages).
- **HSTS.** Not offered: cPanel has no setting for it, and the plugin does not change `.htaccess`.
- **3.x databases.** Databases of AutoInstall SSL versions up to 3.6.6 are left alone by the move. 3.6.7 already removed them on servers that went through it.
- **Signed updates need PHP 8.4.** On cPanel's own PHP older than 8.4 the Updates page says so; install new versions by hand.
- **cPanel's notification bell.** It does not accept messages from plugins, so alerts are shown on the certificate list and sent by e-mail only.

![The plugin under the Meridian theme](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/cpanel-meridian.png)
*Under Meridian the page opens on its own, with a "Back to cPanel" link.*
