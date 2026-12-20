# Command Line

All commands run with cPanel's own PHP. `P` below stands for `/usr/local/cpanel/3rdparty/bin/php` and `B` for `/usr/local/cpanel/3rdparty/autoinstallssl/bin`.

## For one account

Run as the account (never as root: the commands refuse it):

```
sudo -u <user> $P $B/sslplugin.php <command>
```

| Command | What it does |
|---------|--------------|
| `version` | the installed version |
| `store:list` | the account's certificates with their state |
| `job:run` | run the account's background job now |
| `reissue:run <id>` | replace one certificate now |
| `key:cleanup` | remove keys the plugin made and no longer uses |
| `store:remove <id>` | take one entry off the account's list |
| `migrate:look` | the account's AutoInstall SSL 3.x orders and whether each can move |
| `migrate:run [<order>]` | move them, or one |

## For the server

As root:

| Command | What it does |
|---------|--------------|
| `$P $B/scheduler.php` | run every account's job now (what cron does every 10 minutes) |
| `$P $B/update.php status` | installed version, last check, last update |
| `$P $B/update.php check` | look for a new version |
| `$P $B/update.php install` | install the new version |
| `$P $B/update.php rollback` | go back one version |
| `$P $B/migrate.php look` | list 3.x orders in every account (changes nothing) |
| `$P $B/migrate.php run [--only=<user>]` | move 3.x orders |

## Install and remove

From the unpacked release package (or a copy of the source):

```
bash packaging/install.sh
bash packaging/uninstall.sh
```

See [Installation](Installation) and [Uninstalling](Uninstalling).
