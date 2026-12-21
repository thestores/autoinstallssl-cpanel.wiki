# Troubleshooting

Start with the [WHM overview](WHM-Overview): warnings at the top and the line under each problem row usually say what is wrong. The [Logs](Logs-and-Diagnostics) page shows every call with its result and trace ID.

| Topic | Page |
|-------|------|
| The install fails, the scheduler does not run, an update does not install | [Install and Updates](Troubleshooting-Install-and-Updates) |
| A token is refused, an order waits, validation does not finish | [Orders and Validation](Troubleshooting-Orders-and-Validation) |
| A certificate is issued but not installed, AutoSSL interferes | [Installation and AutoSSL](Troubleshooting-Installation-and-AutoSSL) |

## Before you contact support

1. Note the **trace ID** of the problem (Logs page, or the code under *Activity* in cPanel).
2. In WHM open **Plugins > AutoInstall SSL** and, on the overview page, choose **Download diagnostics**. Your browser saves one text file; it holds no tokens, keys or credentials.
3. Write to apisupport@thesslstore.com with both.
