<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/autoinstall-ssl-cpanel.png" alt="AutoInstall SSL for cPanel" width="460">
</p>

<p align="center"><b>Paid SSL certificates in cPanel, set up by pasting one token.</b></p>

<p align="center">Works with certificates from</p>
<p align="center">
  <a href="https://www.thesslstore.com/"><img src="https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/thesslstore.png" alt="The SSL Store" height="56"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.gogetssl.com/"><img src="https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/gogetssl.png" alt="GoGetSSL" height="56"></a>
</p>

AutoInstall SSL is a cPanel & WHM plugin for hosting providers who sell SSL certificates. One plugin serves both **TheSSLStore** and **GoGetSSL** partners: it recognises each provider's tokens by itself, and you can sell from either one or both on the same server.

You sell a certificate, and your customer gets a **token**. In cPanel the customer pastes the token and picks the website. The plugin does the rest: it creates the private key on your server, places the order, proves the domain to the certificate authority, installs the certificate and replaces it before it ends. Nobody copies a CSR, a key or a certificate by hand.

**Version:** 4.1.2, the next version after AutoInstall SSL 3.8.1. It installs over 3.x and moves its orders by itself (see [Moving from AutoInstall SSL 3.x](Moving-from-AutoInstall-SSL-3.x)).<br>
**Requires:** cPanel & WHM 134 LTS or newer on Linux ([Requirements](Requirements)).<br>
**Download:** [latest release](https://github.com/thestores/autoinstallssl-cpanel/releases/latest) · [Installation](Installation)

![The customer's certificate list in cPanel](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/cpanel-certificates.png)
*The customer's certificate list in cPanel: what needs attention first, then every certificate with its status.*

## Key benefits

**For you, the hosting provider**

- **Sell SSL without support work.** No CSR tickets, no files sent by e-mail, no "how do I install it" questions. The customer pastes a token; the plugin does everything else.
- **Certificates that do not run out unnoticed.** Each certificate is replaced before it ends for as long as the order runs, and the customer is told in time when the order itself needs a renewal.
- **Your brand, not ours.** Your name or logo, accent colour, support link and renewal link on the customer pages and alert e-mails. Customers never see a provider's name. See [Branding](Branding).
- **Both providers in one plugin.** TheSSLStore and GoGetSSL tokens work side by side. See [Supported Providers](Supported-Providers).
- **Your prices stay private.** No page shows what you paid, and prices are kept out of every log. See [Security](Security).
- **Everything in view.** A WHM overview of every account's certificates, a log of every call with trace IDs, and a diagnostics file for support in one click. See [WHM Overview](WHM-Overview).
- **Safe updates.** Signed releases, checked file by file, with an automatic step back if the new version does not start. See [Updates](Updates).
- **Paid certificates through AutoSSL.** An ACME subscription (Sectigo ACME, RapidSSL or GeoTrust Plan & Automate) can replace Let's Encrypt as cPanel's AutoSSL provider. See [AutoSSL with an ACME Subscription](AutoSSL-with-an-ACME-Subscription).

**For your customers, the website owners**

- **One token, a few minutes.** A domain-validated certificate is usually installed within minutes of pasting the token.
- **Validation done for them.** A validation file or DNS record is put in place by itself; an approval e-mail is only the fallback. See [Domain Validation](Domain-Validation).
- **The private key stays on the server.** It is made in their own cPanel account and never leaves it. See [Adding a Certificate](Adding-a-Certificate).
- **Clear status.** Every certificate shows what it covers, when it ends and what, if anything, needs their attention. See [The Certificate Page](The-Certificate-Page).
- **Their language.** The cPanel pages follow the account's language (English and French). See [Languages](Languages).

## Where do you want to start?

| You are... | Start here |
|----------|-----------|
| **A hosting provider** installing the plugin for the first time | 1. [How It Works](How-It-Works) (5-minute read)<br>2. [Quick Start](Quick-Start) (install, connect and test in about 15 minutes)<br>3. [Go-Live Checklist](Go-Live-Checklist) |
| **Running AutoInstall SSL 3.x** on your servers | 1. [Moving from AutoInstall SSL 3.x](Moving-from-AutoInstall-SSL-3.x)<br>2. [Installation](Installation) |
| **A website owner** with a token from your host | [Customer Guide](Customer-Guide) |
| **Running it day to day** and looking for an answer | [Troubleshooting](Troubleshooting), [FAQ](FAQ), or the topic in the sidebar |
| **Not sure what a word means** (token, DCV, SAN, reissue) | [Glossary](Glossary) |

## Need help?

1. Check [Troubleshooting](Troubleshooting) first.
2. Download the diagnostics file: in WHM open **Plugins > AutoInstall SSL**, and on the overview page choose **Download diagnostics**. Your browser saves one text file with the plugin and cPanel versions, the settings, every certificate's state and the recent problems with their trace IDs. It holds no tokens, keys or credentials. See [Logs and Diagnostics](Logs-and-Diagnostics).
3. Write to **apisupport@thesslstore.com** (one address for TheSSLStore and GoGetSSL partners) and attach the file.
