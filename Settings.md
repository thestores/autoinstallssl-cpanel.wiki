# Settings

**WHM > Plugins > AutoInstall SSL > Settings**. Every setting applies to the whole server.

![WHM settings](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/whm-settings.png)

## Reseller API credentials

Partner Code and API key for live certificates, and for the test environment if you use Test mode. **Save and try the credentials** tries each pair at once. See [Reseller API Credentials](Reseller-API-Credentials).

## ACME subscription for AutoSSL

ACME server address, EAB key ID and EAB HMAC key of a subscription that should feed cPanel's AutoSSL. **Save and check the address** tries the address at once. See [AutoSSL with an ACME Subscription](AutoSSL-with-an-ACME-Subscription).

## How your customers see it

| Setting | What it does |
|---------|--------------|
| Name shown above the pages | Your brand on the pages, in e-mails and in key names |
| Logo | PNG, JPG or WebP up to 1 MB, shown in place of the name |
| Accent colour | Buttons and links; empty = default blue |
| Support page | Link at the foot of every customer page |
| Renewal page | Shown when an order ends soon, and in renewal e-mails |

See [Branding](Branding).

## E-mail alerts

| Setting | What it does |
|---------|--------------|
| E-mail alerts | Alerts to customers on or off |
| Send a copy to | Your own address gets a copy of every alert |

See [E-mail Alerts](E-mail-Alerts).

## Validation

| Setting | Default | What it does |
|---------|---------|--------------|
| Change a DNS record to an approval e-mail after (hours) | 8 | A DNS proof not confirmed in this time becomes an approval e-mail to `admin@` the domain. 0 = never. |
| The same for a wildcard name, after (minutes) | 65 | A wildcard cannot use a file, so it gets less time. 0 = never. |

See [Domain Validation](Domain-Validation).

## Updates

**Install new versions automatically**: off by default. Off: a new version is only shown, you install it on the Updates page. On: the daily check installs it by itself. See [Updates](Updates).

## Test mode

Tokens that have a test environment are checked against it (see [Supported Providers](Supported-Providers)); certificates are not trusted by browsers. For trying the plugin out only. Keep it off on a server with real customers.

Settings are kept in `/var/cpanel/autoinstallssl/config.json` (readable by the accounts, holds no secrets). Credentials and the ACME HMAC key are kept separately, for root only.
