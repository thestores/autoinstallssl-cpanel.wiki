# AutoInstall SSL for cPanel

Let your hosting customers set up a paid SSL certificate in cPanel by pasting one token.

AutoInstall SSL is a cPanel & WHM plugin. You sell a certificate from your TheSSLStore partner account, and your customer gets a **token**. In cPanel the customer pastes the token and picks the website. The plugin does the rest: it creates the private key on your server, places the order, proves the domain to the certificate authority, installs the certificate and replaces it before it ends. Nobody copies a CSR, a key or a certificate by hand.

**Version:** 4.0.0, the next version after AutoInstall SSL 3.8.1. It installs over 3.x and moves its orders by itself (see [Moving from AutoInstall SSL 3.x](Moving-from-AutoInstall-SSL-3.x)).
**Requires:** cPanel & WHM 134 LTS or newer on Linux ([Requirements](Requirements)).

![The customer's certificate list in cPanel](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/cpanel-certificates.png)
*The customer's certificate list in cPanel: what needs attention first, then every certificate with its status.*

## Where do you want to start?

| You are... | Start here |
|----------|-----------|
| **A hosting provider** installing the plugin for the first time | 1. [How It Works](How-It-Works) (5-minute read)<br>2. [Quick Start](Quick-Start) (install, connect and test in about 15 minutes)<br>3. [Go-Live Checklist](Go-Live-Checklist) |
| **Running AutoInstall SSL 3.x** on your servers | 1. [Moving from AutoInstall SSL 3.x](Moving-from-AutoInstall-SSL-3.x)<br>2. [Installation](Installation) |
| **A website owner** with a token from your host | [Customer Guide](Customer-Guide) |
| **Running it day to day** and looking for an answer | [Troubleshooting](Troubleshooting), [FAQ](FAQ), or the topic in the sidebar |
| **Not sure what a word means** (token, DCV, SAN, reissue) | [Glossary](Glossary) |

## What the plugin takes care of

- **Ordering without paperwork.** The customer pastes a token and picks the website. The private key is made in the customer's own cPanel account and never leaves the server. See [Adding a Certificate](Adding-a-Certificate).
- **Domain validation.** A validation file or DNS record is put in place by itself; an approval e-mail is only the fallback. See [Domain Validation](Domain-Validation).
- **Installation and replacement.** The certificate is installed as soon as it is issued and replaced before it ends, for as long as the order runs. See [Renewals and Replacement](Renewals-and-Replacement).
- **Your brand.** Your name or logo, accent colour, support link and renewal link on the customer pages and alert e-mails. See [Branding](Branding).
- **AutoSSL with paid certificates.** An ACME subscription (Sectigo ACME, RapidSSL or GeoTrust Plan & Automate) can replace Let's Encrypt as cPanel's AutoSSL provider. See [AutoSSL with an ACME Subscription](AutoSSL-with-an-ACME-Subscription).
- **Visibility for you.** A WHM overview of every account's certificates, a log of every call with trace IDs, and a diagnostics file for support. See [WHM Overview](WHM-Overview).
- **Safe updates.** Signed releases, checked file by file, with an automatic step back if the new version does not start. See [Updates](Updates).

## Need help?

- Check [Troubleshooting](Troubleshooting) first.
- **Download diagnostics** on the WHM overview gives one text file with everything support needs (no tokens, no keys).
- TheSSLStore support: support@thesslstore.com, phone 727-388-4240.
