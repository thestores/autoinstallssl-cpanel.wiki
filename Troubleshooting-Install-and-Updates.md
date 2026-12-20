# Troubleshooting: Install and Updates

## The install script stops

| Message | Cause and fix |
|---------|---------------|
| Run as root. | Run `bash packaging/install.sh` as root, not with a normal user. |
| cPanel is not installed on this server. | The plugin is for cPanel & WHM servers only. |
| This version needs cPanel & WHM 134 or newer | Update cPanel first. Nothing was changed, and AutoInstall SSL 3.x (if there) keeps working. |

The script changes nothing before its checks pass, and it can be run again safely.

## "The cron entry is missing" on the overview

`/etc/cron.d/autoinstallssl` was removed. Run the install script again; settings and certificates are kept.

## "No run has finished for over an hour"

1. Check that cron runs: `systemctl status crond` (AlmaLinux, CloudLinux) or `systemctl status cron` (Ubuntu).
2. Run the scheduler by hand and look at its output:
   `/usr/local/cpanel/3rdparty/bin/php /usr/local/cpanel/3rdparty/autoinstallssl/bin/scheduler.php`
3. A run that ends early with an error points at a full disk or a broken PHP; the Logs page and `/usr/local/cpanel/logs/error_log` show more.

## The Updates page says the update server cannot be reached

- The server needs outgoing HTTPS to `ggssl.com`. Try `curl -sI https://ggssl.com/cdn/releases/cpanel-unified/release.json`.
- A firewall (CSF, Imunify360) may block outgoing connections from root's PHP.

## The Updates page says PHP is too old

The signature check needs cPanel's own PHP 8.4 (cPanel 138 ships it). Update cPanel, or install the new version by hand with the [installation](Installation) command.

## An update was stopped

The page says why: the signature, the product, the version, the checksum or a file in the package did not match. Nothing was changed. Try again later; if it keeps failing, send the diagnostics file to support.

## An update went wrong

If the new version does not start, the previous one is put back by itself. You can also choose **Go back to version X** on the Updates page, or run `update.php rollback`.

## The icon does not show in cPanel

- Check that the feature **AutoInstall SSL** is on in the account's feature list ([Who Can Use It](Who-Can-Use-It)).
- Under Meridian the plugin opens on its own page; the icon is in the Tools list under *Security*.
- Run the install script again to register the icon in both themes.
