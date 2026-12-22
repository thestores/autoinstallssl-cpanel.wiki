# Glossary

| Word | Meaning |
|------|---------|
| **Token** | The code that stands for one certificate order. The customer pastes it in cPanel. Tokens are 54 or 64 characters long, depending on the provider ([Supported Providers](Supported-Providers)). |
| **Reseller API credentials** | Your Partner Code and API key (auth token). Saved once in WHM; needed for 54-character tokens, whose every call is made with them by your server. |
| **Order** | What you sold: a certificate product for a period (for example 1 year or a multi-year plan). One order can give several certificates over its life. |
| **Certificate** | What the certificate authority issues for an order. It may last shorter than the order; the plugin replaces it before it ends. |
| **Reissue** / **Replace now** | A new certificate for the same order, with a new key and possibly other names. Free and unlimited during the order. |
| **Renewal** | A new order after the old one ends. The customer buys it from you and gets a new token. |
| **CSR** | Certificate signing request. Made by the plugin from the private key; the customer never sees it. |
| **Private key** | The secret half of the certificate. Created and kept in the customer's cPanel SSL storage (*SSL/TLS > Private Keys*). |
| **DCV** | Domain control validation: proving to the certificate authority that the domain is yours. By file, DNS record or approval e-mail. |
| **DV / OV / EV** | Domain-validated, organisation-validated and extended-validation certificates. OV and EV also check the organisation, which takes days. |
| **SAN** | Subject alternative name: an extra name on a multi-name certificate. |
| **Wildcard** | A name like `*.example.com` that covers every subdomain one level down. Always proven by DNS. |
| **CAA record** | A DNS record that names the certificate authorities allowed to issue for a domain. |
| **ACME** | The protocol AutoSSL and Let's Encrypt use to issue certificates. Some paid subscriptions (Sectigo ACME, RapidSSL / GeoTrust Plan & Automate) work with it too. |
| **EAB** | External account binding: the key ID and HMAC key that tie an ACME client to a paid subscription. |
| **AutoSSL** | cPanel's own feature that issues free certificates (by default from Let's Encrypt). |
| **Relay** | The small root service that makes the calls that need your reseller API credentials, for the accounts. See [Security](Security). |
| **Trace ID** | A short code on every logged call and problem. Give it to support. |
| **Test mode** | Tokens that have a test environment are checked against it; certificates are not trusted by browsers. |
| **Feature** | The cPanel feature *AutoInstall SSL*, switched on or off per feature list in Feature Manager. |
| **3.x** | The earlier AutoInstall SSL for cPanel, replaced by 4.1.2. |
