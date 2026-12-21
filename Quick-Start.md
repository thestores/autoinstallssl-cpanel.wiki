# Quick Start

Install, connect and test AutoInstall SSL in about 15 minutes. You need root SSH access to a cPanel & WHM server (134 LTS or newer) and your SSL provider partner account (TheSSLStore or GoGetSSL).

## 1. Install the plugin

As root on the server:

```
cd /root && curl -fsSO https://ggssl.com/cdn/releases/cpanel-unified/4.1.1/autoinstallssl-cpanel-4.1.1.zip
mkdir autoinstallssl-4.1.1 && cd autoinstallssl-4.1.1 && unzip -q ../autoinstallssl-cpanel-4.1.1.zip
bash packaging/install.sh
```

The script prints `Installed version 4.1.1.` at the end. Details: [Installation](Installation).

> **Running AutoInstall SSL 3.x?** The same command replaces it and moves its orders by itself. Read [Moving from AutoInstall SSL 3.x](Moving-from-AutoInstall-SSL-3.x) first.

## 2. Save your reseller API credentials (54-character tokens)

Your provider's tokens are 54 or 64 characters long ([Supported Providers](Supported-Providers)). 64-character tokens work on their own: skip this step. For 54-character tokens:

1. In your partner account, open the API settings and copy the **Partner Code** and the **API key** (auth token).
2. In WHM open **Plugins > AutoInstall SSL > Settings**.
3. Under **Reseller API credentials**, enter the pair for live certificates. To test first, also enter the pair of your sandbox account.
4. Choose **Save and try the credentials**. Each pair is tried at once.

See [Reseller API Credentials](Reseller-API-Credentials).

## 3. Test with a test token

1. If your provider has a sandbox (see [Supported Providers](Supported-Providers)), switch **Test mode** on in **Settings** and save. The overview shows a yellow "Test mode is on" warning from now on.
2. Order a test certificate from your provider and copy its token.
3. Log in to a cPanel account on the server (WHM > List Accounts > the cPanel icon), open **Security > AutoInstall SSL**, choose **Add certificate** and paste the token.
4. Pick a domain that points to this server and send the form.
5. Within a few minutes the certificate shows **Active**. Test certificates are not trusted by browsers; that is expected.

## 4. Brand it

In **Settings**, set the name shown above the pages (or upload your logo), the accent colour, your support page and your renewal page. See [Branding](Branding).

## 5. Go live

Switch **Test mode** off, check who may use the plugin in **Feature Manager**, and work through the [Go-Live Checklist](Go-Live-Checklist).
