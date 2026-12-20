# Uninstalling

As root:

```
bash /usr/local/cpanel/3rdparty/autoinstallssl/packaging/uninstall.sh
```

## What goes

- the program, the cPanel pages and icon, the WHM page;
- the cron entry and the cPanel hooks;
- the relay;
- the AutoSSL provider (if AutoSSL used it, AutoSSL is switched back to Let's Encrypt first);
- the server settings and credentials in `/var/cpanel/autoinstallssl/`.

## What stays

- **Every certificate and key**, and what the websites serve. They live in cPanel's own storage and stay installed.
- Each account's list (`~/.sslplugin/`) in its home folder.

> **Watch out** After uninstalling, nothing replaces the certificates before they end. Customers need another way to keep their websites covered, for example AutoSSL.

To install again later, run the [installation](Installation) command. Accounts' lists are picked up again; the reseller API credentials must be saved again.
