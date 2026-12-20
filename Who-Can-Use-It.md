# Who Can Use It

## Customers: the feature in Feature Manager

The install adds the cPanel feature **AutoInstall SSL**.

1. In WHM open **Packages > Feature Manager**.
2. Edit a feature list and tick or untick **AutoInstall SSL**.
3. Save.

Accounts of the packages that use the list then see the icon under **Security**, or not.

> **Good to know** Switching the feature off only hides the pages. Certificates that already exist keep being replaced and installed, so a website never runs into an expired certificate because of it.

An account sees and manages only its own domains. Nothing is shared between accounts.

## Administrators: the WHM page

**Plugins > AutoInstall SSL** in WHM is for root, and for resellers with all privileges. Other resellers do not see it.

| Page | What it is for |
|------|----------------|
| Overview | every account's certificates, counters, warnings ([WHM Overview](WHM-Overview)) |
| Logs | every call and problem with its trace ID ([Logs and Diagnostics](Logs-and-Diagnostics)) |
| Settings | credentials, branding, alerts, validation timing, updates, test mode ([Settings](Settings)) |
| Updates | new versions, install, go back ([Updates](Updates)) |
| Move from 3.x | the orders of AutoInstall SSL 3.x ([Moving from AutoInstall SSL 3.x](Moving-from-AutoInstall-SSL-3.x)) |
