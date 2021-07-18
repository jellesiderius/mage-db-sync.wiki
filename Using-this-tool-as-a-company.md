The easiest way to share database configurations as a company is to set up a private repository with the `config/databases/production.json` and `config/databases/staging.json` files. You can then symlink them and use/update them as a company.

In this example `mage-db-sync-databases` is the private company repository.

````
Navigate to mage-db-sync/config/databases and symlink the files

ln -s ../../../mage-db-sync-databases/staging.json staging.json
ln -s ../../../mage-db-sync-databases/production.json production.json
````