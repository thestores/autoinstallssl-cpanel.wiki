# Working with cPanel's SSL Tools

AutoInstall SSL uses cPanel's own storage and tools, so it works beside everything else cPanel does with certificates.

## Where keys and certificates live

In the account's **SSL/TLS** storage (*Private Keys*, *Certificates*, *Manage SSL sites*). The plugin creates keys there, installs certificates through cPanel, and never keeps a copy elsewhere. If the plugin is removed, every certificate stays installed.

## AutoSSL

- Certificates of this plugin are replaced well before they end, so AutoSSL leaves them alone.
- If **Manage AutoSSL > Options > "Allow AutoSSL to replace invalid or expiring non-AutoSSL certificates"** is on, AutoSSL steps in only when one is broken or in its last 3 days, for example after an order ended without renewal. Switch the option off if AutoSSL should never touch them. The WHM overview warns while it is on.
- A name taken off a certificate on a replacement is given back to AutoSSL when the account has AutoSSL and the domain is not excluded from it.
- With an ACME subscription, AutoSSL itself can issue paid certificates: see [AutoSSL with an ACME Subscription](AutoSSL-with-an-ACME-Subscription).

## Another certificate on the website

A website that got another valid certificate after ours (an upload in SSL/TLS, AutoSSL) keeps it. Ours is shown as **Not in use**, and the customer can put it back from its page.

## HTTPS redirect

The certificate page offers cPanel's own **Force HTTPS Redirect** per website. HSTS is not offered: cPanel has no setting for it, and the plugin does not change the website's `.htaccess`.

## DNS

DNS records for validation are added through cPanel's zone editor, only when this server really answers for the domain, and removed after issue.

## CloudLinux and CageFS

The pages and the background job run outside the account's cage, so nothing has to be added to CageFS.
