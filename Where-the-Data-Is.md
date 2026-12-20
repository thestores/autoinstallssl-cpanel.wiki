# Where the Data Is

| What | Where | Who can read it |
|------|-------|-----------------|
| Program | `/usr/local/cpanel/3rdparty/autoinstallssl/` | everyone (no secrets) |
| Kept previous version (for going back) | `/usr/local/cpanel/3rdparty/autoinstallssl-update/` | root |
| Server settings, logo | `/var/cpanel/autoinstallssl/config.json` and logo files | every account (no secrets) |
| Reseller API credentials | `/var/cpanel/autoinstallssl/credentials.json` | root |
| ACME subscription for AutoSSL | `/var/cpanel/autoinstallssl/acme.json` | root |
| Relay records, product rules | `/var/cpanel/autoinstallssl/relay/` | root |
| Update state | `/var/cpanel/autoinstallssl/update.json` | root |
| Move from 3.x results | `/var/cpanel/autoinstallssl/migration.json` | root |
| Server log and log copies | `/var/cpanel/autoinstallssl/logs/` | root |
| Each account's certificate list | `~/.sslplugin/` (store, activity log) | that account |
| Customer ACME subscription | `~/.sslplugin/acme.json`, `acme-state.json` | that account |
| Private keys and certificates | the account's cPanel SSL storage (*SSL/TLS*) | that account |
| Background jobs | `/etc/cron.d/autoinstallssl` | root |

## Left behind by 3.x until the move is over

| What | Where |
|------|-------|
| 3.x settings | `/var/cpanel/autoinstallssl/legacy-3x/` |
| 3.x key file | `/root/.autoinstallssl.key` |
| 3.x order list per account | `~/.autoinstallssl/` |

Deleted by the daily task once the move is over. See [Moving from AutoInstall SSL 3.x](Moving-from-AutoInstall-SSL-3.x).

## Backups

Back up `/var/cpanel/autoinstallssl/` with the server, and the home folders as cPanel does anyway. An account restored from a cPanel backup brings its `~/.sslplugin/` list and its keys along.
