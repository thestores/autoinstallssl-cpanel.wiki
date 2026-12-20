# Best Practices

Habits that keep certificates flowing and support tickets few.

## Before customers use it

- **Test with the sandbox first.** Test mode plus a sandbox token shows the whole journey without a real purchase. Switch Test mode off before go-live.
- **Set your support and renewal links.** They appear on every customer page and in the alert e-mails, so a customer with a question or an ending order knows where to go.
- **Leave the cron entry alone.** `/etc/cron.d/autoinstallssl` drives everything that happens without the customer: validation, installs, replacements, alerts and updates.

## Domains and validation

- **Point domains to the server before ordering.** The validation file works only when the name points to this server. The form warns, but a customer who orders anyway waits for a DNS proof or an approval e-mail.
- **Host DNS on the server where you can.** When your server answers for the domain, DNS records (and wildcard proofs) are added by themselves. Otherwise the customer adds the record at their DNS provider.
- **Check CAA records.** A CAA record that does not name the certificate authority blocks the order. The form says so before anything is ordered.

## Day to day

- **Look at the WHM overview now and then.** What needs attention comes first; the counters show orders that end within 30 days.
- **Quote the trace ID.** Every problem in the logs has one. Support finds the call in seconds with it.
- **Send the diagnostics file.** *Download diagnostics* on the overview gives support versions, settings (without secrets), every certificate's state and recent problems in one file.
- **Keep the renewal flow simple.** When an order ends, the customer needs a new token from you. Make your renewal page sell exactly that.

## AutoSSL

- **Decide on "Allow AutoSSL to replace invalid or expiring non-AutoSSL certificates".** With it on, AutoSSL steps in only when a paid certificate is broken or in its last 3 days, for example after an order ended without renewal. With it off, AutoSSL never touches them.

## Updates

- **Install updates soon.** Updates are signed and checked file by file, and step back by themselves if the new version does not start. Turning on automatic installs is safe for most servers.
