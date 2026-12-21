# Reseller API Credentials

Tokens of 54 characters do not work on their own: every call for such a token is made by your server with your reseller **Partner Code** and **API key**. You save them once in WHM. Tokens of 64 characters work on their own and need no credentials. Which tokens your provider gives: [Supported Providers](Supported-Providers).

## How to save them

1. In your partner account, open the API settings and copy the **Partner Code** and the **API key** (auth token). For tests, do the same in your sandbox account.
2. In WHM open **Plugins > AutoInstall SSL > Settings**.
3. Under **Reseller API credentials**, enter the pair for live certificates and, if you use Test mode, the pair for the test environment.
4. Choose **Save and try the credentials**. Each pair is tried at once and the page says whether it works.

To change only the Partner Code, leave the API key field empty: the saved key is kept.

## How they are protected

- The key is stored for root only (`/var/cpanel/autoinstallssl/credentials.json`, mode 0600). It is never shown again and never reaches a cPanel account.
- A cPanel account never calls the SSL provider with your credentials itself. Its pages and background job hand each call to a small root service, the **relay**, which:
  - checks that the customer's token belongs to the order;
  - allows only the plugin's own calls, on that one order;
  - takes your cost and prices out of every answer;
  - blocks an account for the rest of the hour after 30 wrong tokens.

See [Security](Security) for the whole picture.

## Without credentials

Customers who paste a 54-character token are told that you have not finished the setup yet. Nothing is lost: everything is tried again once the credentials are saved.

## The product list

With the credentials, the server also reads your product list once a day. The order form then knows each product's rules, for example whether the main name may or must be a wildcard. Prices and product names are not kept and never reach an account.

## Coming from 3.x

AutoInstall SSL 3.8.x kept your credentials encrypted. The install takes them over by itself when no pair is saved yet for that mode; credentials you saved in 4.x are never replaced. See [Moving from AutoInstall SSL 3.x](Moving-from-AutoInstall-SSL-3.x).
