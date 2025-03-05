## Requirements
- [NodeJS](https://nodejs.org/en/) >= 19.7.0
- [Magerun2](https://github.com/netz98/n98-magerun2) >= 5.2.0 & < 8.0.0
- [PHP](https://www.php.net/)

## Optional requirements
- [WP CLI](https://wp-cli.org/#installing) when using Wordpress databases to import

## Installing mage-db-sync
Download this repository to your machine and navigate to it with CLI. Then follow the following instructions:
1. Download [the latest version](https://github.com/jellesiderius/mage-db-sync/releases/latest) of mage-db-sync, or clone it to your local machine with `git clone https://github.com/jellesiderius/mage-db-sync.git`
2. `npm i -g` in the root folder of this tool. This will install the tool as a Node package
3. Remove `.sample` from `config/settings.json.sample` and [follow these instructions](https://github.com/jellesiderius/mage-db-sync/wiki/Configuring-settings-and-databases#configuring-settings)
4. Remove `.sample` from the files in `config/database` and [follow these instructions](https://github.com/jellesiderius/mage-db-sync/wiki/Configuring-settings-and-databases#configuring-databases)