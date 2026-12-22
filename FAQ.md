# FAQ

## For hosting providers

**Do I need WHMCS?**
No. Any billing system works, as long as the customer gets the token of their order. With WHMCS, your provider's WHMCS module handles the sale and shows the token with the service (see [Supported Providers](Supported-Providers)).

**Can a customer see my prices?**
No. No page shows what you paid, prices are kept out of every log, and calls that use your reseller API credentials go through the relay on your server, which takes your cost and prices out of every answer. See [Security](Security).

**Does it replace AutoSSL?**
No. AutoSSL keeps issuing free certificates where no paid certificate is installed, and leaves the paid ones alone. With an ACME subscription you can also make AutoSSL itself issue paid certificates ([AutoSSL with an ACME Subscription](AutoSSL-with-an-ACME-Subscription)).

**What happens to my customers' certificates if I remove the plugin?**
They stay installed until they end; only the automatic replacement stops. See [Uninstalling](Uninstalling).

**Can I hide the plugin from some packages?**
Yes, with the feature *AutoInstall SSL* in Feature Manager. Existing certificates keep being replaced. See [Who Can Use It](Who-Can-Use-It).

**Will 3.x servers update to 4.1.2 by themselves?**
No. 3.x has no working self-update, so you install 4.1.2 once by hand. The orders move by themselves. See [Moving from AutoInstall SSL 3.x](Moving-from-AutoInstall-SSL-3.x).

**Can I test without buying certificates?**
Yes. Use a test token from your provider; where your provider has a sandbox, switch on Test mode and save the sandbox credentials. See [Quick Start](Quick-Start) and [Supported Providers](Supported-Providers).

**Which certificates work?**
DV, OV and EV SSL certificates of DigiCert, Sectigo, GeoTrust, Thawte and RapidSSL: single-name, multi-name and wildcard. See [Supported Providers](Supported-Providers).

## For website owners

**Where do I get a token?**
From your hosting provider, when you buy an SSL certificate from them.

**How long does it take?**
A DV certificate is usually installed within a few minutes. OV and EV take one to three days (a few more for EV) because the organisation is checked.

**Do I need to do anything when the certificate ends?**
No, as long as your order runs: it is replaced by itself. When the order ends, you buy a renewal from your hosting provider and add the new token. See [Renewals and Replacement](Renewals-and-Replacement).

**Can I use the certificate on another server too?**
Yes. Download the certificate, intermediates and key (or a PFX file) on the certificate page. See [The Certificate Page](The-Certificate-Page).

**My DNS is at another provider. Does it still work?**
Yes. The validation file works when the domain points to the server. For DNS proof (and wildcards), the page shows the record to add at your DNS provider.

**I installed my own certificate. Will the plugin overwrite it?**
No. A certificate you put on the website after ours is left alone; ours shows *Not in use*.
