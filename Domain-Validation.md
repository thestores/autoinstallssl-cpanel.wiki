# Domain Validation

Before a certificate is issued, the certificate authority checks that the domain is yours. AutoInstall SSL does this for you. File and DNS record come first; an approval e-mail is only the fallback.

## The three ways

![Prove a name another way](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/cpanel-proof.png)
*"Prove this name another way": a file on the website, a DNS record or an approval e-mail to one of the addresses the authority accepts.*

### File

A small file is placed in the website's folder under `/.well-known/pki-validation/`. The certificate authority reads it over plain HTTP. cPanel's HTTPS redirect leaves this folder on HTTP, so it works with the redirect on. The file is removed after the certificate is issued.

Works when the name points to this server. Not possible for wildcard names.

### DNS record

- **DNS on this server**: when this server really answers for the domain, the record is added to the zone in cPanel by itself and removed after issue.
- **DNS elsewhere**: the certificate page shows the record (name, type, value). Add it at your DNS provider and choose **Check again**.

Before the certificate authority is asked to look, the record is looked up through the server's resolver; a check that finds nothing would make the authority wait about an hour. A record that is still not seen after an hour is reported anyway, in case the server's resolver is wrong.

Wildcard names are always proven this way.

### Approval e-mail

When a DNS record is not confirmed in time, the plugin changes that name to an approval e-mail to `admin@` the domain, once per name: after 8 hours for a normal name and 65 minutes for a wildcard (your hosting provider can change both). The customer is told by e-mail and on the page. Open the e-mail and approve.

## On the page of a waiting certificate

![A certificate waiting for validation](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/cpanel-waiting.png)
*A certificate in progress: each name shows whether it is proven, and "Check again" asks the authority to look now. For OV and EV the organisation check is shown too.*

Each name shows whether it is proven and how. For a name that waits you can:

- **Check again**: ask the certificate authority to look at the proof now.
- **Use another way to prove this name**: switch between file, DNS record and approval e-mail (no file for wildcards).
- **Send the approval e-mail again**.

## How often the plugin looks

The background job looks at waiting orders every 15 minutes. It never asks the certificate authority again right after placing a proof: the first check is after 5 minutes, then at most hourly, so the authority does not block the domain for asking too often.

## OV and EV

Besides the domain names, the certificate authority checks the organisation (official registers, phone call, e-mail to the contact). That takes one to three days, a few more for EV, and happens outside the plugin. The page shows that the organisation is being checked, and when it is confirmed where the authority reports it.

See also: [Troubleshooting - Orders and Validation](Troubleshooting-Orders-and-Validation).
