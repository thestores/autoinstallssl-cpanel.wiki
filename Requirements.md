# Requirements

| What | Needed |
|------|--------|
| cPanel & WHM | 134 LTS or newer |
| Operating system | Any Linux cPanel supports: AlmaLinux, Rocky Linux, CloudLinux, Ubuntu |
| PHP | cPanel's own PHP (`/usr/local/cpanel/3rdparty/bin/php`), which every cPanel server has. 8.4 or newer for signed updates (cPanel 138 ships 8.4). |
| Network | Outgoing HTTPS (port 443) from the server to your SSL provider and to the update server |
| cron | The scheduler runs every five minutes from `/etc/cron.d/autoinstallssl` |
| Themes | Jupiter and Meridian (both get the plugin's pages) |
| Partner account | A partner account with your SSL provider, and for 54-character tokens its API credentials ([Supported Providers](Supported-Providers), [Reseller API Credentials](Reseller-API-Credentials)) |
| For AutoSSL with ACME | cPanel's Let's Encrypt provider package `cpanel-letsencrypt-v2`, installed on every cPanel server by default |

Your server's own PHP version for websites does not matter: the plugin always runs on cPanel's own PHP.

## Servers older than cPanel 134

AutoInstall SSL 4.1.1 does not install there. Such servers can only keep AutoInstall SSL 3.x, which gets no further updates. Update cPanel first; then install 4.1.1 and the 3.x orders move by themselves.

## Tried on

See [Compatibility](Compatibility) for every platform and feature that has been walked through, including CloudLinux with CageFS and Ubuntu 22.04 / 24.04.
