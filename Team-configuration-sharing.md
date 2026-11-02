Keep shared server definitions in a private Git repository and link it to `~/.mage-db-sync/config/databases`. Each developer keeps their own `settings.json` and SSH private key.

## Prepare the repository

Use this structure:

```text
mage-db-sync-databases/
├── production.json
└── staging.json
```

Both files use the [database configuration format](https://github.com/jellesiderius/mage-db-sync/wiki/Configuring-settings-and-databases#remote-servers). Prefer SSH key authentication and leave `password` empty. Keep private keys and personal settings out of the repository.

## Link the configuration

Install mage-db-sync first so `~/.mage-db-sync/config/databases` exists. Then clone the shared repository:

```sh
git clone git@github.com:your-team/mage-db-sync-databases.git \
  "$HOME/.mage-db-sync/team-databases"
```

Move your existing database configuration to a backup and link the shared directory:

```sh
mv "$HOME/.mage-db-sync/config/databases" \
  "$HOME/.mage-db-sync/config/databases.backup-$(date +%Y%m%d-%H%M%S)"
ln -s "$HOME/.mage-db-sync/team-databases" \
  "$HOME/.mage-db-sync/config/databases"
```

Use this setup once. To switch repositories later, replace the symlink rather than moving the linked directory again.

Check that the linked directory contains both JSON files:

```sh
ls ~/.mage-db-sync/config/databases/
```

## Update shared definitions

```sh
git -C ~/.mage-db-sync/team-databases pull --ff-only
```

For a change, edit the JSON files in that repository, commit and push. Teammates pull the update before their next sync. Keep the download directory and global SSH key path in each developer's `settings.json`. Leave shared `localProjectFolder` values empty when paths differ.

Custom command files use a separate package-relative lookup. See [Project commands](https://github.com/jellesiderius/mage-db-sync/wiki/Custom-project-configuration#project-commands) before sharing those files.
