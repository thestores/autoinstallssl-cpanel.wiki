# The Certificate Page

Choose a certificate on the list to open its page. It shows the status, the names and how each is proven, the order reference, the order period, the day the order ends, and what you can do.

![A certificate's page](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/cpanel-certificate-page.png)

## Download

As soon as the certificate is issued, also when it is not installed here (yet), you can download:

- the certificate (`.crt`), the intermediates, or both in one file;
- the private key, for as long as it is in your cPanel account;
- a PFX file (certificate, intermediates and key in one, for Windows), protected by a password you choose (at least 8 characters).

Your website here needs none of these files; they are for using the certificate somewhere else as well, for example on another server or a load balancer.

> **Watch out** Whoever has the private key can pretend to be your website. Download it only when another system needs it, and keep the file safe.

## Replace now

**Replace now** asks for a new certificate for the same order right away (a reissue), for example:

- to add or remove a name (some orders only allow adding names, up to the number the order includes; names already on such a certificate stay);
- when the private key may have been seen by someone else.

The website keeps the current certificate until the new one is installed. You rarely need this: the certificate is replaced by itself before it ends. A replacement never lasts longer than the order: for that, the order has to be renewed.

## Renew

When the order ends soon, the page says so. Buy the renewal from your hosting provider (the renewal link is on the page), choose **I have a new token** and paste it. The form comes filled in from the old certificate. The old certificate stays until the new one is installed. See [Renewals and Replacement](Renewals-and-Replacement).

## HTTPS for visitors

Per website, switch **Redirect visitors to HTTPS** on or off. A visitor who opens `http://` is then sent to `https://`. Validation files stay reachable over HTTP, so future certificates can still be proven. Switch it on when every page of your website works over HTTPS. cPanel applies the change within about a minute.

## Activity

**Activity** lists what was done for your certificates, newest first, with a short code that helps support find the details.

## Replaced somewhere else

If a newer certificate was issued for this order somewhere else (for example in the provider's client area, or on another server), with a private key this server does not have, the page asks you to choose. Nothing changes on your website until you do.

- **Take over here**: request a new certificate with a key of this server. The one made elsewhere may stop working some time later.
- **I uploaded the key, look again**: add the private key in cPanel (*SSL/TLS > Private Keys*), then let the plugin look again.
- **Leave it to the other system**: this server stops replacing the certificate and only installs a new version once its key is here.

## Not in use

If you installed another certificate on the website after this one, yours is left in place and this one shows **Not in use**. You can put it back from its page.

## Remove from this list

A certificate that was never installed, or one a newer order replaced, can be removed from the list. A never-installed one's token stays valid and can be added again.
