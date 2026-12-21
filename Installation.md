# Installation

Installing takes a few minutes and one command as root. Check the [Requirements](Requirements) first.

## How to install

1. Log in to the server over SSH as root.
2. Download and unpack the signed release package:

   ```
   cd /root && curl -fsSO https://ggssl.com/cdn/releases/cpanel-unified/4.0.2/autoinstallssl-cpanel-4.0.2.zip
   mkdir autoinstallssl-4.0.2 && cd autoinstallssl-4.0.2 && unzip -q ../autoinstallssl-cpanel-4.0.2.zip
   ```

3. Run the install script:

   ```
   bash packaging/install.sh
   ```

The script prints each step and ends with `Installed version 4.0.2.`

> **Watch out** On a server with AutoInstall SSL 3.x, the script replaces 3.x in place and starts moving its orders in the background. Read [Moving from AutoInstall SSL 3.x](Moving-from-AutoInstall-SSL-3.x) first.

## What the install puts where

| Part | Place |
|------|-------|
| Program | `/usr/local/cpanel/3rdparty/autoinstallssl/` |
| cPanel pages and icon | Jupiter and Meridian themes, *Security* section |
| WHM page | *Plugins > AutoInstall SSL* |
| Relay (root service for the accounts' calls) | cPanel admin binary and UAPI module `AutoInstallSsl` |
| AutoSSL provider | *AutoInstall SSL (ACME)* in *Manage AutoSSL > Providers* |
| Background jobs | `/etc/cron.d/autoinstallssl` |
| cPanel hooks | account removed, renamed, restored or moved; domain removed |
| Server settings | `/var/cpanel/autoinstallssl/` |

The install changes no website and no certificate.

## Check the installation

```
/usr/local/cpanel/3rdparty/bin/php /usr/local/cpanel/3rdparty/autoinstallssl/bin/sslplugin.php version
```

Then open **WHM > Plugins > AutoInstall SSL**. The overview should show no warning about the scheduler.

## Next steps

1. [Save your reseller API credentials](Reseller-API-Credentials).
2. [Decide who can use it](Who-Can-Use-It).
3. [Brand the customer pages](Branding).
4. Work through the [Go-Live Checklist](Go-Live-Checklist).

## Installing a newer version by hand

Running the install script of a newer version over an older one updates it. Settings and the accounts' certificates are kept. Normally you don't need this: the plugin updates itself from WHM ([Updates](Updates)).
