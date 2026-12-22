# Updates

AutoInstall SSL updates itself from WHM. Releases are signed, and every file is checked before anything changes.

## How you get a new version

The plugin looks for a new version once a day. A new version is shown on the WHM overview and on the **Updates** page with its notes.

- **Install** starts the update in the background. It takes about a minute, and the customer pages keep working meanwhile.
- With **Install new versions automatically** on (in [Settings](Settings)), the daily check installs it by itself.

![Updates page](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/whm-updates.png)

## What is checked first

Before anything changes, the plugin checks:

1. the publisher's signature on the release description (the plugin carries the public keys);
2. that the release is for this product and newer than the installed version (never the same or an older one);
3. the size and checksum of the downloaded package, and every file in it against the signed list. A file too many, missing or changed stops the update.

## Automatic step back

The installed version is kept as a copy. The new version is installed with its own installer and checked: it must start and report its version. If it does not, the kept copy is installed again by itself.

**Go back to version X** on the Updates page does the same by hand, one step back only.

Settings and the accounts' certificates are not touched by an update or by going back.

## Needs PHP 8.4

The signature check needs cPanel's own PHP 8.4 or newer (cPanel 138 ships it). With an older PHP the Updates page says so and nothing is installed; update cPanel, or install the new version by hand with the [installation](Installation) command.

## Network

The check reaches `https://ggssl.com/cdn/releases/cpanel-unified/` and sends nothing but a normal web request: no data about your server or customers.

## From the command line

As root:

```
/usr/local/cpanel/3rdparty/bin/php /usr/local/cpanel/3rdparty/autoinstallssl/bin/update.php status
/usr/local/cpanel/3rdparty/bin/php /usr/local/cpanel/3rdparty/autoinstallssl/bin/update.php check
/usr/local/cpanel/3rdparty/bin/php /usr/local/cpanel/3rdparty/autoinstallssl/bin/update.php install
/usr/local/cpanel/3rdparty/bin/php /usr/local/cpanel/3rdparty/autoinstallssl/bin/update.php rollback
```

## Coming from 3.x

AutoInstall SSL 3.x has no working self-update, so the first install of 4.1.2 is done by hand. From then on, updates come through WHM.
