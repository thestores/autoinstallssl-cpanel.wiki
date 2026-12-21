# Adding a Certificate

## Step by step

![Step 1: paste the token](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/cpanel-add.png)
*Step 1: the customer pastes the token.*

![Step 2: choose what to protect](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/cpanel-configure.png)
*Step 2: the website, the contact and how to prove the domain. "Automatic" fits most websites.*

1. In cPanel open **Security > AutoInstall SSL**.
2. Choose **Add certificate** and paste the token from your hosting provider.
3. Choose the domain the certificate should protect.
4. If your certificate can cover more names, tick the ones you want: the `www.` address, other domains and subdomains of your account. If your order includes wildcard names, **More options** also lists `*.` names (for example `*.example.com`, every subdomain of example.com). Wildcards are always proven with a DNS record.
5. Fill in the contact and send the form.

An **organisation-validated certificate (OV or EV)** also asks for your organisation's legal name, address, region, postal code, country and phone, exactly as registered. The certificate authority checks them in official registers and may phone the organisation. This usually takes one to three days, a few more for EV. The page shows that the organisation is being checked; nothing else is needed from you.

## If the form warns you first

Before anything is ordered, the form looks at your domain the way the certificate authority will. It may say:

| Warning | What to do |
|---------|------------|
| **The CAA record allows only ...** | Your domain's DNS names the authorities that may issue for it, and the one of your certificate is missing. Add it to the CAA record, or remove the record. |
| **... does not point to any server yet** | The domain has no address record, or points elsewhere. Point it to this server, or choose a DNS record as the proof. |
| **A test file could not be seen from outside** | Something in front of the website (a proxy, a firewall, a redirect) hides the validation file. Fix it, or choose a DNS record as the proof. |

Fix it and send the form again, or tick **Place the order anyway**. A DNS change you made a moment ago can take a while to be seen.

## What happens next

- The private key is created in your cPanel account (*SSL/TLS > Private Keys*).
- The order is placed with the certificate authority.
- Your domain is proven ([Domain Validation](Domain-Validation)).
- The certificate is installed on the website as soon as it is issued.

If the order cannot be placed (for example the token was already used), the page says why and nothing is ordered.

## Names the authority left out

Sometimes the certificate authority issues a certificate without one of the ordered names, usually a `www.` name that points to no server. The certificate page then shows **Not in this certificate: ...** with the names. Point the name to this server if you use it, then use **Replace now** on the certificate page to get a certificate that has it.
