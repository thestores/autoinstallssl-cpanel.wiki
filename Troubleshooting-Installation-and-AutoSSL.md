# Troubleshooting: Installation and AutoSSL

## Issued, but not installed

- **Ready to install** is normal for up to five minutes: the next run installs it. **Install now** on the certificate page does it at once.
- **The private key is not on this server.** The certificate was made with a key that is not in the account's SSL storage (for example after a reissue somewhere else). Upload the key in cPanel (*SSL/TLS > Private Keys*), then choose **I uploaded the key, look again**, or **Take over here** for a new certificate.
- **The install failed.** The page shows cPanel's message. The certificate that was there before is put back, and the plugin tries again after an hour.

## The website still shows the old certificate

- cPanel reloads the web server gracefully after an install; give it a minute.
- Check the website from outside, not on the server's own address: `openssl s_client -connect <server IP>:443 -servername <domain>`.
- If the website uses a CDN or proxy, that one serves its own certificate.

## "Another certificate is in use on this website"

Someone installed another certificate after ours (an upload or AutoSSL). Ours shows **Not in use**. Put it back from its page if you want it there.

## AutoSSL replaced a paid certificate

*Manage AutoSSL > Options > "Allow AutoSSL to replace invalid or expiring non-AutoSSL certificates"* lets AutoSSL step in when a paid certificate is broken or in its last 3 days, for example after its order ended. Renew the order, or switch the option off. See [Working with cPanel's SSL Tools](Working-with-cPanels-SSL-Tools).

## AutoSSL with the ACME provider issues nothing

- **"This name is not on the ACME subscription"** in the AutoSSL log: add the name to the subscription; it is picked up within the hour.
- **Provider not listed** in *Manage AutoSSL > Providers*: cPanel's `cpanel-letsencrypt-v2` package is missing. Install it with cPanel's package tools.
- **Address check fails** in Settings: check the ACME server address and that the server can reach it over HTTPS.

## "Needs your decision"

A newer certificate for the order was made somewhere else. Nothing changed on the website. Choose on the certificate page ([The Certificate Page](The-Certificate-Page#replaced-somewhere-else)).

## After a server move

The plugin pauses for an account moved from another server until the customer confirms the move on the AutoInstall SSL page. Ask the customer to open the page and confirm.
