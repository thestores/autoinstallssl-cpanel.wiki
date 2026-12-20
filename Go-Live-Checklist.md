# Go-Live Checklist

Before your customers use AutoInstall SSL, check each line.

## Server

- [ ] cPanel & WHM 134 LTS or newer; cPanel's own PHP is 8.4 or newer for signed updates ([Requirements](Requirements)).
- [ ] `bin/sslplugin.php version` prints 4.0.x ([Command Line](Command-Line)).
- [ ] The WHM overview shows no warning about the cron entry or about runs that did not finish ([WHM Overview](WHM-Overview)).
- [ ] The server can reach TheSSLStore over HTTPS (outgoing port 443).

## Credentials and mode

- [ ] Live reseller API credentials saved and tried ([Reseller API Credentials](Reseller-API-Credentials)).
- [ ] **Test mode is off**. With it on, tokens are checked against the sandbox and certificates are not trusted.

## Customers

- [ ] The feature **AutoInstall SSL** is on in the feature lists of the packages that should have it ([Who Can Use It](Who-Can-Use-It)).
- [ ] You know how the customer gets the token: shown in your client area, or sent by e-mail (with the TheSSLStore Plugin for WHMCS it is on the service's admin tab as "Certificate Token").
- [ ] Your brand name or logo, accent colour, support page and renewal page are set ([Branding](Branding)).
- [ ] E-mail alerts are on, and a copy address is set if your support team wants to see them ([E-mail Alerts](E-mail-Alerts)).
- [ ] Your customers know where to find it: point them to the [Customer Guide](Customer-Guide).

## AutoSSL

- [ ] Decide whether AutoSSL may replace certificates it did not issue (*Manage AutoSSL > Options*). See [Working with cPanel's SSL Tools](Working-with-cPanels-SSL-Tools).
- [ ] If you sell an ACME subscription for the whole server, set up the provider ([AutoSSL with an ACME Subscription](AutoSSL-with-an-ACME-Subscription)).

## Updates

- [ ] Decide whether new versions install by themselves (**Install new versions automatically** in Settings) or after your click on the Updates page ([Updates](Updates)).

## Moving from 3.x

- [ ] The **Move from 3.x** page shows no order that still waits, or you know why each one waits ([Moving from AutoInstall SSL 3.x](Moving-from-AutoInstall-SSL-3.x)).
