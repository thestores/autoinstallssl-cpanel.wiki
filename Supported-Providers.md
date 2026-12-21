# Supported Providers

AutoInstall SSL works with certificates sold through **TheSSLStore** and **GoGetSSL** partner accounts. It recognises each provider's tokens by itself, so one server can serve customers of both. Everything else in this wiki applies to both providers; this page lists the few places where they differ.

<p>
  <a href="https://www.thesslstore.com/"><img src="https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/thesslstore.png" alt="The SSL Store" height="48"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.gogetssl.com/"><img src="https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/gogetssl.png" alt="GoGetSSL" height="48"></a>
</p>

## At a glance

| | TheSSLStore | GoGetSSL |
|---|---|---|
| Token | 54 characters | 64 characters (digits and the letters a to f) |
| [Reseller API credentials](Reseller-API-Credentials) in WHM | Needed: your Partner Code and API key | Not needed: the token works on its own |
| [Test mode](Settings) | Tokens are checked against the TheSSLStore sandbox (save the sandbox credentials too) | No effect: GoGetSSL tokens always use the live service |
| Product rules (for example a wildcard main name) | Read once a day from your product list | Taken from the order the token stands for |
| Organisation form for OV / EV in cPanel | Yes | Not yet: the order does not tell the plugin its validation type |
| [ACME subscriptions](AutoSSL-with-an-ACME-Subscription) | Yes (tried with RapidSSL Plan & Automate) | Yes (tried with Sectigo ACME) |
| WHMCS module that sells the certificate and shows the token | [TheSSLStore Plugin for WHMCS](https://github.com/thestores/whmcs/wiki) | [GoGetSSL Module for WHMCS](https://github.com/gogetssl/whmcs/wiki) |

Certificate brands: DigiCert, Sectigo, GeoTrust, Thawte and RapidSSL, as your provider account offers them. DV, OV and EV SSL certificates work, single-name, multi-name (SAN) and wildcard.

## Support

One address for partners of both providers: **apisupport@thesslstore.com**. Attach the diagnostics file from the WHM overview (see [Logs and Diagnostics](Logs-and-Diagnostics)).
