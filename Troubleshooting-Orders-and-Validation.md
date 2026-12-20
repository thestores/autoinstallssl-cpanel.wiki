# Troubleshooting: Orders and Validation

## The token is refused

| What the page says | Cause and fix |
|--------------------|---------------|
| Your hosting provider has not finished setting up this kind of certificate on the server yet | No reseller API credentials are saved for this mode. Save them in WHM ([Reseller API Credentials](Reseller-API-Credentials)). It is tried again automatically. |
| This does not look like a certificate token | Part of the code is missing. Copy the whole token again. |
| This token was not accepted | A typo, or a token of the other environment: sandbox tokens work only in Test mode, live tokens only with Test mode off. |
| This token is already used for another certificate | The token is on the list already, maybe in another account on this server. |
| This token can no longer be used / This certificate order was cancelled or has ended | The order ended or was cancelled. A new token is needed. |
| The token could not be checked right now | TheSSLStore could not be reached. Try again later. |
| Too many wrong tokens. Please try again later. | After 30 wrong tokens in an hour the account is blocked for the rest of that hour. |

## The order waits for validation

Open the certificate page: each name shows its proof and state.

- **File proof does not finish.** The name must point to this server, and nothing may hide `/.well-known/pki-validation/` (a CDN or proxy in front, a redirect to another host, a security plugin). Fix it and choose **Check again**, or use a DNS record.
- **DNS record not found.** The record must be added exactly as shown, at the DNS provider that really answers for the domain. Changes can take time to be seen. The authority is only asked once the record is seen, and after one hour anyway.
- **DNS proof changed to an approval e-mail.** The record was not confirmed in time (8 hours, 65 minutes for a wildcard by default). The e-mail goes to `admin@` the domain. Open it and approve, or switch back to DNS.
- **OV / EV.** The organisation check takes one to three days (more for EV) and happens with the certificate authority, outside the plugin.

## The certificate authority refuses the order

- **CAA record.** A CAA record that does not name the certificate authority blocks the order. Add the authority or remove the record; the form warns about this before ordering.
- **Name not allowed.** Some products refuse certain names (for example a wildcard main name on a product without wildcards). The page shows the authority's message.

## A name is missing from the certificate

The page shows **Not in this certificate: ...**. The authority issued without a name it could not check, usually a `www.` name with no address record. Point the name to this server, then **Replace now**.

## Where to look

The **Activity** list in cPanel and the **Logs** page in WHM show each call with the answer and a trace ID. Quote the trace ID to support.
