The easiest way to share database configurations within a development team is to set up a private repository with the ` ~/.mage-db-sync/config/databases/staging.json` and `~/.mage-db-sync/config/databases/production.json` files. After this step, you can symlink the files.

In this example `mage-db-sync-databases` is the private team repository.

````
Navigate to  ~/.mage-db-sync/config/database and symlink the files

ln -s ../../../mage-db-sync-databases/staging.json staging.json
ln -s ../../../mage-db-sync-databases/production.json production.json
````