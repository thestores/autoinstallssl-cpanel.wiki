# Background Jobs

Everything that happens without the customer runs from one cron file, `/etc/cron.d/autoinstallssl`, written by the install script.

| Job | When | What it does |
|-----|------|--------------|
| **Scheduler** (`bin/scheduler.php`) | every 10 minutes | runs each account's job, one account after the other |
| **Update check** (`bin/update.php check --auto`) | once a day, at a random time at night | looks for a new version; installs it if automatic installs are on |
| **Move from 3.x** (`bin/migrate.php auto`) | once a day, at a random time at night | moves 3.x orders that could not move yet, then deletes 3.x's files when the move is over; does nothing on a server that never had 3.x |

## The account job

For each account that has certificates, the scheduler starts the job **as that account** (never as root). The job:

- looks at waiting orders (every 15 minutes), places and cleans up validation files and DNS records, and asks the certificate authority to check;
- installs issued certificates, and tries a failed install again after an hour;
- replaces certificates before they end, and backs off after failures (1, 4, 12, 24 hours);
- looks once a day at issued certificates, to notice a cancelled order or a certificate replaced somewhere else;
- issues and renews certificates of a [customer ACME subscription](Customer-ACME-Subscription);
- sends [e-mail alerts](E-mail-Alerts), at most five per run.

Only one scheduler runs at a time. An account's job never runs at the same moment as a move from 3.x.

## Start it now

**Check all accounts now** on the [WHM overview](WHM-Overview), or for one account from the [command line](Command-Line):

```
sudo -u <user> /usr/local/cpanel/3rdparty/bin/php /usr/local/cpanel/3rdparty/autoinstallssl/bin/sslplugin.php job:run
```

## When the cron file is missing

The WHM overview warns. Run the install script again; it writes the file back without touching settings or certificates.
