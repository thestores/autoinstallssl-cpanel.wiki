# WHM Overview

**WHM > Plugins > AutoInstall SSL** opens the overview: every account's certificates with status, end date and last check. What needs attention comes first.

![The WHM overview](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/whm-overview.png)

## Counters

| Counter | Counts |
|---------|--------|
| Certificates | all certificates, and on how many accounts |
| Active | installed and protecting a website |
| In progress | waiting for validation or issue |
| Need attention | a problem, or a decision the customer must make |
| End within 30 days | certificates whose end is near |
| Orders to renew | orders that end soon or ended; the customer needs a new token from you |

## Buttons

- **Check all accounts now**: starts the background run at once instead of waiting up to five minutes.
- **Download diagnostics**: one text file for support. See [Logs and Diagnostics](Logs-and-Diagnostics).
- **Logs**, **Settings**, **Updates**, **Move from 3.x**: the other WHM pages.

## Warnings at the top

| Warning | Why |
|---------|-----|
| **Test mode is on** | Tokens go to the sandbox; certificates are not trusted. Switch it off in [Settings](Settings) before customers use the plugin. |
| The cron entry is missing | `/etc/cron.d/autoinstallssl` is gone; nothing runs in the background. Run the install script again. |
| No run has finished for over an hour | The background job is stuck or failing. See [Troubleshooting - Install and Updates](Troubleshooting-Install-and-Updates). |
| AutoSSL may replace certificates it did not issue | *Manage AutoSSL > Options* lets AutoSSL step in on paid certificates in their last days. See [Working with cPanel's SSL Tools](Working-with-cPanels-SSL-Tools). |
| A new version is available | Shown with a link to [Updates](Updates). |
| 3.x orders still wait | Shown while orders of AutoInstall SSL 3.x could not move yet. |

## Each row

Account, domain (and how many more names), status, when the certificate ends (and when its order ends, if that comes first), and when the plugin last looked. A line under the row explains a problem or a decision. Statuses are explained in [Certificate Statuses](Certificate-Statuses).

The overview reads what the background job saved; it never calls the SSL provider itself.
