# How It Works

A five-minute read on what happens between "customer bought a certificate" and "website shows the padlock".

## The journey of one certificate

1. **You sell the certificate.** Your customer orders an SSL certificate from you, for example in WHMCS. Your SSL provider creates the order and a **token** for it. The customer gets the token.
2. **The customer pastes the token.** In cPanel, under *Security*, the customer opens **AutoInstall SSL**, chooses **Add certificate** and pastes the token. The plugin checks it with your SSL provider through your server.
3. **The customer picks the website.** The form lists the account's own domains. The customer ticks the main domain and, if the order allows more names, `www.`, other domains, subdomains or wildcard names. OV and EV orders also ask for the organisation.
4. **The plugin checks the domain first.** Before anything is ordered it looks at the domain the way the certificate authority will: CAA records, where the name points, whether a test file can be read from outside. The customer gets a warning and can fix it or order anyway.
5. **The key and the order.** The private key is created in the customer's cPanel SSL storage. The certificate request (CSR) is made from it and the order is completed with your SSL provider.
6. **Domain validation.** The plugin puts a validation file on the website, or a DNS record in the zone when your server answers for the domain, and asks the certificate authority to look. An approval e-mail is only used when a DNS record is not seen in time. See [Domain Validation](Domain-Validation).
7. **Installation.** As soon as the certificate is issued, the plugin installs it on the website through cPanel. If the install fails, the certificate that was there before is put back.
8. **Replacement.** For as long as the order runs, the plugin replaces the certificate before it ends (when a third of its lifetime is left, at most 30 days before the end). The customer does nothing.
9. **Renewal of the order.** When the order itself ends, only you can sell the next one. The customer is told 30, 14 and 7 days before, renews with you, gets a new token and adds it on the certificate's page. The form comes filled in from the old certificate. See [Renewals and Replacement](Renewals-and-Replacement).

Most DV certificates go from token to installed in a few minutes. The customer can close the page; the work goes on in the background.

## Who does what

| Part | Runs as | Does |
|------|---------|------|
| The customer pages in cPanel | the cPanel account | the token, the form, the certificate page, downloads |
| The background job (every 10 minutes) | each cPanel account, one after the other | checks orders, places proofs, installs, replaces, sends alerts |
| The relay | root | makes the calls that need your reseller API credentials, after checking the token belongs to the order |
| The WHM pages | root | overview, logs, settings, updates, move from 3.x |

Nothing an account does can reach another account's certificates or your credentials. See [Security](Security).

## What stays in cPanel's hands

The plugin uses cPanel's own tools for everything a website serves: keys and certificates live in the account's **SSL/TLS** storage, installs go through cPanel, DNS records through cPanel's zone editor, and the HTTPS redirect is cPanel's own *Force HTTPS Redirect*. If the plugin is removed, every certificate stays installed. See [Working with cPanel's SSL Tools](Working-with-cPanels-SSL-Tools).
