# Moving from AutoInstall SSL 3.x

AutoInstall SSL 4.1.0 is the next version after 3.8.1. It has the same plugin ID (`autoinstallssl`), so it installs **in place of** 3.x; the two cannot run side by side. 3.x gets no further updates.

You install 4.1.0 once with the [installation](Installation) command. Everything else happens by itself: 3.x is removed, its settings and orders move, and the certificates on your customers' websites stay exactly as they are.

## What the install does

- Removes 3.x's program, pages, icon, WHM page, background tasks and relay, and puts 4.x's in their place under the same names. The feature **AutoInstall SSL** keeps the choices made in Feature Manager.
- Sets 3.x's settings aside in `/var/cpanel/autoinstallssl/legacy-3x/` (root only), with its reseller API credentials and test/live mode.
- Leaves each account's 3.x order list (`~/.autoinstallssl/`) and 3.x's key file (`/root/.autoinstallssl.key`) in place until the move is over.
- Installs nothing on any website and changes no certificate.

## The move of the orders

Right after the install, in the background:

1. 3.x's reseller API credentials are taken over (only for a mode that has none in 4.x), and its test/live mode once.
2. Every 3.x order that can move is moved: the token 3.x saved becomes 4.x's token, the order goes onto the account's certificate list, and an issued certificate stays as it is. The key 3.x made is found in the account's cPanel SSL storage, so nothing is reissued and the customer is not asked for anything.
3. An order 3.x had asked a new certificate for, and not installed yet, gets that certificate installed.

An order that could not move is tried again once a day. The WHM overview says how many still wait.

## The Move from 3.x page

![Move from AutoInstall SSL 3.x](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/whm-migrate.png)
*The Move from 3.x page after the move: every 3.x order moved, and 3.x's files deleted.*

**WHM > Plugins > AutoInstall SSL > Move from 3.x** shows every 3.x order in every account and what happened to it.

- **Look for orders** changes nothing: it lists the orders and whether each can move.
- **Move** takes every order that can move now.
- **Take over the credentials** copies 3.x's credentials for a mode that has none here.

Orders that are not moved, with the reason on the page:

| Reason | What it means |
|--------|---------------|
| Replaced by 3.x | 3.x replaced it with a newer order itself; nothing to move. |
| Ended | The order was cancelled or has ended. |
| Domain gone | The domain is no longer in that account. |
| Not used | The website uses another certificate now. |
| No token | 3.x kept no usable token. See below. |
| Failed | The move was tried and did not work out; the text says why. |

### Orders 3.x kept no token for

Some older 3.x orders have no saved token. 4.1.0 reads it by the order number with your reseller API credentials. Because a customer could edit the 3.x list, the token is used only when the order's domain belongs to that account **and** its website on this server already serves that order's certificate. Such an order is taken over as it is, never installed anew. Otherwise the page says why, and the customer adds the token on the AutoInstall SSL page.

## When the move is over: 3.x's files are deleted

The daily task deletes what 3.x left behind: each account's `~/.autoinstallssl/` (deleted with that account's rights), `legacy-3x/` and `/root/.autoinstallssl.key`. It happens:

- once every 3.x order is moved or done with, and 3.x's credentials are saved in 4.x;
- never sooner than **7 days** after the first automatic move, so a moved order can still be compared with 3.x's record;
- at the latest after **90 days**, even if some orders never could move (their customers add the token on the page).

The Move from 3.x page shows the date. After it, the daily task does nothing. Databases of 3.x versions up to 3.6.6 are left alone.

## From the command line

```
/usr/local/cpanel/3rdparty/bin/php /usr/local/cpanel/3rdparty/autoinstallssl/bin/migrate.php look
/usr/local/cpanel/3rdparty/bin/php /usr/local/cpanel/3rdparty/autoinstallssl/bin/migrate.php run [--only=<user>]
```

The move runs with each account's own rights and never at the same time as the background job.

## Servers older than cPanel 134

4.1.0 does not install there. Update cPanel first.
