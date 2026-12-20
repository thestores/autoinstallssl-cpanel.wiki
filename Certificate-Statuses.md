# Certificate Statuses

Every certificate on the customer's list, and on the WHM overview, has one status.

| Status | Meaning | What to do |
|--------|---------|------------|
| **Not set up** | The token is accepted, no website chosen yet. | Open it and choose the website. |
| **In progress** | The certificate authority is checking the request. | Usually nothing. The page shows each name's proof. |
| **Ready to install** | Issued, not installed yet. | Installed with the next run, or **Install now**. |
| **Active** | Installed and protecting the website. | Nothing. |
| **Renew soon** | The order behind the certificate ends soon. | Buy the renewal, get a new token, choose **Renew**. |
| **Renewing** / **Replacing** | A new version is on its way. | Nothing; the current certificate stays until the new one is installed. |
| **Not in use** | The website uses another certificate now. | Leave it, or put this one back on the certificate page. |
| **Replaced** | A newer order took over the website. | Nothing; kept for your records, can be removed. |
| **Needs your decision** | A newer certificate for this order was made somewhere else, with a key this server does not have. | Choose on the certificate page ([The Certificate Page](The-Certificate-Page#replaced-somewhere-else)). |
| **Managed elsewhere** | You chose to let another system replace this certificate. | Nothing; switch back on the page if you want. |
| **Needs attention** | Something went wrong. | The page says what. |
| **Order ended** / **Ended** | The order has ended. | Ask the hosting provider for a new token. |

## Needs your attention

At the top of the customer's list, **Needs your attention** gathers what waits for the customer: a decision, a stuck validation, an order that ends soon, an order that ended. Each line links to the certificate.

![Needs your attention](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-cpanel/images/cpanel-certificates.png)
