# E-mail Alerts

The plugin tells the account owner by e-mail when something needs them.

## When an e-mail is sent

- Validation is stuck (a name still not proven after a day, or a file proof that is slow).
- Something failed, for example an install or a replacement.
- A DNS proof was changed to an approval e-mail.
- The order behind a certificate ends soon: 30, 14 and 7 days before, more urgently each time, with your renewal link.
- An order was cancelled, also one whose certificate was not installed yet.
- A certificate is about to expire.

The same things are listed under **Needs your attention** at the top of the account's certificate list. cPanel's notification bell does not accept messages from plugins, so there is nothing there.

## Where they go

![E-mail alerts in cPanel](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/cpanel-alerts.png)
*The customer chooses whether alert e-mails are sent and to which address.*

To the contact address of the cPanel account (*Contact Information*). They are sent from the account's own address on the server, with the name from your [branding](Branding).

Each customer can, under **E-mail alerts** on the certificates page, send them to another address or switch them off for their account.

## Settings for you

In **WHM > Plugins > AutoInstall SSL > Settings**:

| Setting | Effect |
|---------|--------|
| **E-mail alerts** | On or off for every account. Off: the customer's own choice has no effect. |
| **Send a copy to** | Your own address gets a copy of every alert, also for accounts whose owner switched them off. Useful to offer the renewal. |

## How they look

Designed HTML mails with your logo and accent colour, plus the same text as plain text for mail programs that show no HTML. In the account's cPanel language (English or French).
