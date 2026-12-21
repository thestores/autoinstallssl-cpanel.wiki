# Compatibility

What AutoInstall SSL for cPanel has been tried on. "Tried" means walked through end to end with sandbox or test certificates.

## Platform

| Platform | Status |
|----------|--------|
| cPanel & WHM 138, AlmaLinux 9, cPanel's PHP 8.4 | Tried |
| cPanel & WHM 134 LTS, the lowest version supported | Tried: signed package, customer pages (Jupiter; 134 has no Meridian), WHM page, background job, a certificate ordered, proven by file, issued and installed |
| CloudLinux OS 9 with CageFS on for the accounts | Tried (cPanel 138): pages in Jupiter and Meridian, background job, a certificate issued and installed. Nothing has to be added to CageFS |
| Ubuntu 22.04 (cPanel 134 LTS) | Tried: install, pages, WHM page, job, AutoSSL provider, alert mail, a certificate issued and installed |
| Ubuntu 24.04 (cPanel 134 LTS) | Tried: signed package, pages, WHM page, job, AutoSSL provider, a certificate issued and installed |
| AlmaLinux 8 / 10, CloudLinux 8 | Not tried yet |
| cPanel & WHM older than 134 | Not supported |

## Themes

| Theme | Status |
|-------|--------|
| Jupiter | Supported, inside cPanel's frame |
| Meridian | Supported, on its own page with a *Back to cPanel* link (see [Known Limits](Known-Limits)) |

## Features

| Feature | Status |
|---------|--------|
| Ordering with a token, file and DNS proof, install | Tried |
| DNS proof on a zone this server answers for | Tried |
| Approval e-mail fallback, change of proof method | Tried |
| Wildcard and multi-name (SAN) orders | Tried |
| OV / EV organisation details | Tried (organisation check status read from the SSL provider where the CA reports it) |
| Replace now, add a name on reissue, takeover | Tried |
| Renewal with a new token | Tried |
| Cancelled order: one e-mail | Tried |
| Customer ACME subscription (DigiCert ACME via RapidSSL Plan & Automate, Sectigo ACME) | Tried |
| AutoSSL provider "AutoInstall SSL (ACME)" | Tried |
| Account removed, renamed, restored; domain removed (hooks) | Tried |
| Account transferred from another server | Not tried yet |
| Downloads (certificate, intermediates, key, PFX) | Tried |
| HTTPS redirect per website | Tried |
| Signed update from WHM, automatic step back, going back | Tried |
| Update from a working AutoInstall SSL 3.8.1 with an order issued and installed by 3.x | Tried: 3.x removed, credentials taken over, the order moved by itself seconds after the install, the same certificate stays on the website |
| Cleanup of 3.x's files after the move | Tried |

Found something that does not work on your platform? Open an issue on [GitHub](https://github.com/thestores/autoinstallssl-cpanel/issues) with the diagnostics file.
