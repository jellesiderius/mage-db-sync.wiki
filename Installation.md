Install mage-db-sync globally with npm, then configure the servers you want to download from.

## Requirements

- macOS or Linux with Node.js 24 or newer, SSH and rsync.
- For local imports: a working Magento project with Composer dependencies and `app/etc/env.php` configured for the local database.
- Magerun2 7.4.0 or newer in the environment where you import. PHP must support your Magento and Magerun versions.
- SSH access to the remote Magento directory, with PHP and either curl or wget available. The tool downloads its own Magerun PHAR on the remote server when needed.

WordPress imports also require [WP-CLI](https://wp-cli.org/) in the local environment.

## Install

```sh
npm install -g mage-db-sync@latest
mage-db-sync --version
```

The installer creates these files if they do not exist:

```text
~/.mage-db-sync/config/
├── settings.json
└── databases/
    ├── production.json
    └── staging.json
```

These files contain examples. [Replace them with your settings](https://github.com/jellesiderius/mage-db-sync/wiki/Configuring-settings-and-databases) before starting a sync.

## DDEV

Start the project and check that Magerun is available inside the web container:

```sh
cd /path/to/your/magento-project
ddev start
ddev exec magerun2 --version
```

Run `mage-db-sync` on the host, from the project directory. It detects `.ddev/config.yaml` and uses DDEV for the import commands.

Without DDEV, check the host installation instead:

```sh
magerun2 --version
```

For development from source, see [Contributing](https://github.com/jellesiderius/mage-db-sync/wiki/Contributing).
