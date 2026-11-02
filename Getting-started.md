[Install the tool](https://github.com/jellesiderius/mage-db-sync/wiki/Installation) and [configure at least one server](https://github.com/jellesiderius/mage-db-sync/wiki/Configuring-settings-and-databases) before starting.

## Run a sync

From your local Magento root directory:

```sh
mage-db-sync start
```

For DDEV projects, run `ddev start` first.

1. Select `staging` or `production`. This selects the remote source.
2. Search for and select a configured project.
3. Select what to download: Magento database, WordPress database or images.
4. Choose a strip preset or custom selection.
5. Choose whether to import locally and sync media when prompted.

The task summary shows the selected source and local import directory. If you choose a local import, the existing local database is replaced.

## Choose a strip mode

| Mode | Result |
| --- | --- |
| `stripped` | Omits data from the configured development table groups, including customer and sales data. |
| `keep customer data` | Alternative preset that currently also strips `@customers`. Use custom selection to keep customer data. |
| `full` | Downloads all table data. |
| `full and human readable` | Downloads all table data with readable SQL formatting. |
| Custom selection | Lets you choose which data groups to keep. Logs, sessions and temporary data are still stripped. |

Stripping empties selected tables in the dump; it does not guarantee that all personal data is removed from extension tables.

## Download or import

For a download only, choose `no` at the import prompt. Files are saved to `general.databaseLocation`. You can download without a local Magento installation.

For a local import, the tool downloads into the project directory, imports the database and applies local URLs, admin credentials and development settings. Temporary import files are removed afterward. The terminal shows the resulting URLs and login details.

The Magento admin account comes from `magentoBackend` in `settings.json`. Existing Magento admin accounts are replaced during configuration.

## WordPress

Set `wordpress` to `true` in the server definition to make the WordPress download option available. Local imports use a `wp/` directory with a working `wp-config.php` and WP-CLI. For multisite domains, see [Project configuration](https://github.com/jellesiderius/mage-db-sync/wiki/Custom-project-configuration#wordpress-multisite).

## Common problems

| Problem | Check |
| --- | --- |
| SSH connection fails | Verify `server`, `username`, `port` and the private key or password in your configuration. |
| Import option is missing | Run from the Magento root, install Composer dependencies and check `localProjectFolder`. |
| Download directory does not exist | Create the directory configured in `general.databaseLocation`. |
| DDEV import fails | Run `ddev start` and check `ddev exec magerun2 --version`. |
| Large dump is missing inside DDEV | Update mage-db-sync. Version 2.2.11 and newer run `ddev mutagen sync` before the Magento import. |
| URLs are incorrect | Set `localProjectUrl` to the local hostname, without a protocol or trailing slash. |

Logs are stored in `~/.mage-db-sync/logs/`. To show debug output:

```sh
DEBUG=true LOG_LEVEL=debug mage-db-sync start
```
