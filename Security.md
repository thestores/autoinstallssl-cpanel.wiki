# Security

How AutoInstall SSL keeps keys, tokens and your reseller credentials safe on a shared server.

## Private keys

- Created in the customer's own cPanel SSL storage, through cPanel, as the account. They never leave the server and are never sent to TheSSLStore: only the certificate request (CSR) is.
- The plugin keeps no copy. Downloads of the key happen only when the customer asks, from their own account, with a warning.

## Your reseller credentials

- Stored for root only (`/var/cpanel/autoinstallssl/credentials.json`, mode 0600), never shown again, never logged, never on a command line.
- A cPanel account never sees them and never calls TheSSLStore with them. Its pages and background job hand each call to the **relay**, a small root service (UAPI `AutoInstallSsl::gateway`, then a cPanel admin binary, then `bin/relay.php`). The relay:
  - checks that the customer's token belongs to the order before anything else;
  - allows only the plugin's own calls, and only on that one order;
  - takes your cost and prices out of every answer;
  - blocks an account for the rest of the hour after 30 wrong tokens.

## Accounts are kept apart

- Each account's work runs with that account's own rights: the pages, the background job, the move from 3.x. Root never opens files inside a home folder for them.
- An account sees and manages only its own domains. Validation files and DNS records are placed only for domains the account owns.
- Each account's list and log (`~/.sslplugin/`) can be read by that account only.

## The pages

- Every change is a POST with a form token bound to the cPanel session, the account and the action.
- All output is escaped; the pages load no outside scripts.

## Logs and diagnostics

- Tokens are shortened in logs; keys, credentials and prices are never written.
- The diagnostics file shows addresses and links only as "set" or "not set".

## Updates

- Releases are signed. The plugin carries the public keys and checks the signature, the product, the version (only newer), the package checksum and every file before anything changes. See [Updates](Updates).

## Cleanup of 3.x

- 3.x's files in each account are deleted with that account's rights, and links are never followed. See [Moving from AutoInstall SSL 3.x](Moving-from-AutoInstall-SSL-3.x).

## Reporting a security problem

Write to TheSSLStore support (support@thesslstore.com) with "Security" in the subject, and do not post details publicly.
