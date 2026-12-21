# Languages

The cPanel pages and the alert e-mails follow the language each account chose in cPanel (*Preferences > Change Language*).

| Language | Status |
|----------|--------|
| English | complete |
| French | complete |
| any other | shown in English |

The WHM pages, the logs and the command line stay in English. Messages the SSL provider or the certificate authority send back (shown in the activity list) are shown as they came.

## How translations work

The texts live in `locales/<code>.php` in the plugin folder, keyed by the English text. In the source, `php tools/i18n.php fr` lists texts that are missing in a language file or no longer used; the tests fail on either.

To ask for another language, open an issue on [GitHub](https://github.com/thestores/autoinstallssl-cpanel/issues).
