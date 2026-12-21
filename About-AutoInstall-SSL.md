# About AutoInstall SSL

AutoInstall SSL lets hosting customers set up paid SSL certificates without technical steps. You sell the certificate, the customer pastes a token in their hosting panel, and the plugin does everything else on your server.

## Who it is for

- **Hosting providers** with cPanel & WHM servers who sell SSL certificates through a **TheSSLStore** or **GoGetSSL** partner account (or both), for example from WHMCS with the [TheSSLStore Plugin for WHMCS](https://github.com/thestores/whmcs/wiki) or the [GoGetSSL Module for WHMCS](https://github.com/gogetssl/whmcs/wiki).
- **Their customers**, the website owners, who want a trusted certificate on their website without generating a CSR, copying files or waiting for e-mails.

## What a token is

When you sell a certificate, your provider creates the order and gives it a **token**: a long code that stands for that one order. You give it to the customer, for example on their service page or in an e-mail (your WHMCS module shows it with the service). The token is all the customer needs in cPanel. It says which certificate was bought, how many names it may cover and how long the order runs.

A TheSSLStore token works together with your **reseller API credentials**, which you save once in WHM; a GoGetSSL token works on its own. Either way the customer can never see your prices or touch another order. See [Supported Providers](Supported-Providers) and [Reseller API Credentials](Reseller-API-Credentials).

## The certificate authorities

TheSSLStore and GoGetSSL sell certificates of DigiCert, Sectigo, GeoTrust, Thawte and RapidSSL. AutoInstall SSL works with their domain-validated (DV), organisation-validated (OV) and extended-validation (EV) SSL certificates, single-name, multi-name (SAN) and wildcard.

## One plugin per panel

AutoInstall SSL exists for three hosting panels. They share the same core and behave the same way:

| Panel | Documentation |
|-------|---------------|
| cPanel & WHM | this wiki |
| Plesk | [autoinstallssl-plesk](https://github.com/thestores/autoinstallssl-plesk) |
| DirectAdmin | [autoinstallssl-da](https://github.com/thestores/autoinstallssl-da) |

## Version history in short

- **3.x** was the first AutoInstall SSL for cPanel. It stops at 3.8.1 and gets no further updates.
- **4.x** (first release 4.0.2; 4.0.0 and 4.0.1 were not released) is a new plugin, written from scratch, that continues the version line. It installs in place of 3.x, takes over its settings and orders, and deletes what 3.x left behind once everything has moved. See [Moving from AutoInstall SSL 3.x](Moving-from-AutoInstall-SSL-3.x).

More about the brand: [autoinstallssl.com](https://autoinstallssl.com/).
