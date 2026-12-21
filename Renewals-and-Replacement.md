# Renewals and Replacement

Two different things keep a website covered:

| | Replacement (reissue) | Renewal |
|---|---|---|
| **When** | Before the certificate ends, while the order runs | When the order itself ends |
| **Who acts** | The plugin, by itself | The customer buys a new order from you |
| **Costs** | Nothing | A new order |
| **Token** | The same | A new token |

Certificates today last much shorter than the orders behind them (a multi-year order gives several certificates). Replacement covers the gap; renewal starts a new order.

## Replacement

![Replace this certificate now](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/cpanel-reissue.png)
*"Replace now" explains what happens before anything changes. Usually not needed: replacement is automatic.*

For as long as the order runs, the plugin replaces the certificate when a third of its lifetime is left, but never earlier than 30 days before it ends. It makes a new key, asks for a new certificate for the same names, proves the domain and installs the new certificate. The website keeps the current one until the new one is in place.

- The certificate that ends within 3 days of the order's end is the order's last one: a replacement cannot give a longer one, so the plugin does not ask.
- After a failed attempt it waits 1 hour, then 4, 12 and 24 hours between tries, and tells the customer when it keeps failing.
- The customer can also use **Replace now** at any time ([The Certificate Page](The-Certificate-Page)).

## Renewal

![Paste the new token](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/cpanel-renew.png)
*After a renewal the customer pastes the new token on the certificate's page; the form is filled in the way the certificate is set up now.*

The customer is told 30, 14 and 7 days before the order ends, more urgently each time, on the certificate page, under **Needs your attention** and by e-mail, with your renewal link ([Branding](Branding)).

1. The customer buys the renewal from you and gets a **new token**.
2. On the certificate's page they choose **I have a new token** and paste it.
3. The form comes filled in with the old settings. They check it and send it.
4. The new order is validated and its certificate installed. The old certificate stays until then.
5. Once the new certificate is installed, the old entry is marked **Replaced** and never touches the website again.

## When nobody renews

The certificate stays until it ends. After that the website shows a browser warning, unless AutoSSL is allowed to step in ([Working with cPanel's SSL Tools](Working-with-cPanels-SSL-Tools)). The entry shows **Order ended**.

## Cancelled orders

The plugin looks once a day whether an order was cancelled. The customer gets one e-mail: that the certificate stops being valid (if it was installed), or that no certificate will come (if it was still on its way).
