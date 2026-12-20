# Customer ACME Subscription

A customer who bought a certificate subscription that works with ACME (for example Sectigo ACME, or RapidSSL / GeoTrust Plan & Automate switched to ACME) can let their websites get certificates from it. This is separate from the [server-wide AutoSSL provider](AutoSSL-with-an-ACME-Subscription): it works per account, as the account.

## How to connect it

1. On the certificate seller's page for the subscription, copy the **ACME server address**, the **EAB key ID** and the **EAB HMAC key**.
2. In cPanel open **AutoInstall SSL > ACME subscription**, paste the three values and choose **Save and connect**.
3. The certificate authority may ask you to accept its terms (DigiCert: Master Services Agreement; Sectigo: Certificate Subscriber Agreement). Tick the box, enter the HMAC key again and save.

![ACME subscription page](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/cpanel-acme.png)

## What happens

Within a few minutes each website gets a certificate for its domain and `www`, proven with a file on the website. It is renewed 30 days before it ends. The page shows per website what was issued and which names were left out:

| Note | Meaning |
|------|---------|
| **not on the subscription** | Add the name to the subscription with your seller; it is included within the hour. |
| **proof failed** | The certificate authority could not read the proof file (does the name point to this server?). Tried again the next day. |

- **Leave out** keeps a website out of the subscription.
- A website with a certificate order of its own (added with a token) is left to that order.
- **Remove the subscription** stops new certificates; the installed ones stay until they end.

The HMAC key is kept in the account's private plugin folder (`~/.sslplugin/acme.json`, mode 0600) and never shown again. Nothing goes through root or your reseller credentials. The WHM overview lists these certificates with the account's other ones.
