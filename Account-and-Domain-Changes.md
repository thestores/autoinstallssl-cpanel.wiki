# Account and Domain Changes

cPanel hooks tell the plugin at once when an account is removed, renamed, restored or transferred, and when a domain is removed. The background job catches anything else within ten minutes.

| What happens | What the plugin does |
|--------------|----------------------|
| **Domain or subdomain removed** | The account's job runs and looks at its websites. A certificate whose website is gone is no longer installed or replaced there. |
| **Account renamed or modified** | The old name leaves the WHM overview; the account's job runs under the new name and looks at its websites. |
| **Account removed** | The account leaves the WHM overview at once. Its certificates went with the account. |
| **Account restored or transferred** from another server | The account's job runs and finds the certificates as "moved from another server". The plugin pauses for the account until the customer confirms the move on the AutoInstall SSL page, so two servers never replace the same certificate. |
| **Account suspended** | Left as it is; the move from 3.x skips it until it is active again. |

Everything here would also happen without the hooks, only later: the scheduler drops accounts that are gone on its next run, and a certificate whose website is gone is noticed by the daily look.

## A certificate replaced somewhere else

If a newer certificate for an order is issued somewhere else (another server, the provider's client area), the plugin notices within a day. Nothing changes on the website. The customer chooses on the certificate page: take it over here, upload the key, or leave it to the other system. See [The Certificate Page](The-Certificate-Page#replaced-somewhere-else).
