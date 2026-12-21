# Logs and Diagnostics

## The Logs page

![WHM Logs page](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/whm-logs.png)
*Every call with its result, time and trace ID; filter by account or problems, or download the list for support.*

**WHM > Plugins > AutoInstall SSL > Logs** lists every call to the SSL provider and every noted problem, per account, newest first:

- time and account;
- what was done (for example "order status", "complete order", "install");
- the result and how long it took;
- the **trace ID**.

Give the trace ID to support when you report a problem: it finds the exact call.

Each account keeps its own log in `~/.sslplugin/activity.jsonl`; the oldest entries go when it reaches 256 KB. The background job keeps a copy for this page (the last 30 days). Tokens are shortened, and nothing secret (keys, credentials, prices) is ever written. The same warning or error is written once in six hours, not at every run.

Customers see their own part of it under **Activity** in cPanel.

## Download diagnostics

In WHM open **Plugins > AutoInstall SSL** and, on the overview page, choose **Download diagnostics**. Your browser saves one text file to send to support (apisupport@thesslstore.com). It holds:

- plugin, cPanel, PHP and system versions;
- whether the scheduler is in place and when it last ran;
- the settings, with addresses and links only as "set" or "not set";
- every certificate with its state and problem;
- the recent problems with their trace IDs.

No tokens, no keys, no credentials.

## Server log

Server-wide events (updates, the move from 3.x, the cleanup of 3.x's files) are kept in `/var/cpanel/autoinstallssl/logs/` and shown on the Logs page too.
