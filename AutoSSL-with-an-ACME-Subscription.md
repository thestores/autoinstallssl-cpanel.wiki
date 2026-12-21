# AutoSSL with an ACME Subscription

An ACME subscription can be the certificate source of cPanel's own **AutoSSL**, in place of Let's Encrypt. AutoSSL then proves, orders, installs and renews the certificates of all accounts itself; the plugin only adds the provider.

Works with:

- Sectigo ACME (certificate as a service);
- RapidSSL or GeoTrust Plan & Automate, switched to ACME.

## How to set it up

1. In your SSL provider's partner account, open the subscription and copy the **ACME server address**, the **EAB key ID** and the **EAB HMAC key**.
2. In WHM open **Plugins > AutoInstall SSL > Settings > ACME subscription for AutoSSL**, enter the three values and choose **Save and check the address**. The address is tried at once.
3. In WHM open **SSL/TLS > Manage AutoSSL > Providers**, choose **AutoInstall SSL (ACME)**, accept the certificate authority's terms (Sectigo: Certificate Subscriber Agreement; DigiCert: Master Services Agreement) and save. WHM registers the ACME account with the subscription.
4. AutoSSL runs every 3 hours, or at once with **Run AutoSSL For All Users** or per user under **Manage Users**.

The HMAC key is stored for root only (`/var/cpanel/autoinstallssl/acme.json`, mode 0600) and never shown again. Leave the field empty to keep the saved key.

## Names on the subscription

Only names on the subscription are certified. The certificate authority refuses a whole order for one name that is not on it, so the provider leaves such names out (the AutoSSL log says "This name is not on the ACME subscription") and asks again after an hour. Names added to the subscription are picked up on the next run. The `www` name of a subscription domain needs no entry of its own.

## Good to know

- Needs cPanel's Let's Encrypt provider package (`cpanel-letsencrypt-v2`), installed on every cPanel server by default. Without it the settings card says the provider is not available.
- Removing the plugin while AutoSSL uses this provider switches AutoSSL back to Let's Encrypt first.
- Websites with a token certificate from AutoInstall SSL keep it: AutoSSL leaves valid certificates alone.

## Per account instead

A customer can also connect their own ACME subscription for their own websites only. See [Customer ACME Subscription](Customer-ACME-Subscription).
