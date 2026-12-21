# Customer Guide

For website owners whose hosting provider offers AutoInstall SSL in cPanel. Hosting providers: you can link your customers to this page.

## What you need

A **certificate token** from your hosting provider. You get it when you buy an SSL certificate from them, usually on the service page of your client area or in an e-mail. The token says which certificate you bought.

## In short

1. In cPanel open **AutoInstall SSL** in the *Security* section.
2. Choose **Add certificate** and paste your token.
3. Choose the domain to protect, fill in the contact and send the form.

That is all. The private key is created in your cPanel account, the order is placed, your domain is proven and the certificate is installed, usually within a few minutes. You can close the page; the work goes on without you. The certificate is then replaced by itself before it ends, for as long as your order runs.

![Add certificate in cPanel](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/cpanel-add.png)

## Read more

- [Adding a Certificate](Adding-a-Certificate): the form step by step, and the warnings it may show.
- [Domain Validation](Domain-Validation): how your domain is proven, and what to do when your DNS is elsewhere.
- [Certificate Statuses](Certificate-Statuses): what each status on your list means.
- [The Certificate Page](The-Certificate-Page): download, replace, renew, HTTPS redirect, activity.
- [E-mail Alerts](E-mail-Alerts): when you get an e-mail, and how to change where it goes.
- [Customer ACME Subscription](Customer-ACME-Subscription): connect an ACME subscription you bought.

## Good to know

![Activity in cPanel](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/cpanel-activity.png)
*Activity: what was done for the account's certificates, newest first. "Only problems" shows what needs a look.*

- The pages and e-mails are in the language you chose in cPanel (*Preferences > Change Language*), when the plugin has it: English and French for now.
- If you install another certificate on the website yourself, it is left alone.
- AutoSSL, cPanel's free certificates, leaves your certificate alone while it is valid.
- Questions about your order or a new token go to your hosting provider: the support link is at the foot of every AutoInstall SSL page.
