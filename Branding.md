# Branding

Your customers see your brand, not ours. Set it in **WHM > Plugins > AutoInstall SSL > Settings**, section **How your customers see it**.

| Setting | What it does |
|---------|--------------|
| **Name shown above the pages** | Your brand name on the customer pages. Also used in the alert e-mails and in the names of the private keys the plugin creates. |
| **Logo** | PNG, JPG or WebP, up to 1 MB; no SVG. Made smaller on upload and shown about 48 pixels high in place of the name. |
| **Accent colour** | Colour of buttons and links. Empty = the default blue. |
| **Support page** | Link at the foot of every customer page, for customers who need your help. |
| **Renewal page** | Where a customer buys the next period of a certificate, for example your client area. Shown when an order ends soon, and in the renewal e-mails. |

Without a name or logo, the pages show the AutoInstall SSL logo.

## In the e-mails

Alert e-mails are designed HTML mails with your logo and accent colour, and the same text as plain text for mail programs without HTML. A WebP logo is left out of e-mails, because many mail programs cannot show it; your name is shown instead. See [E-mail Alerts](E-mail-Alerts).

## Where the logo is kept

The uploaded logo is kept in `/var/cpanel/autoinstallssl/` and served with the pages. Upload a new one to replace it.
