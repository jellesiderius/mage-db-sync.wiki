Configuration lives in `~/.mage-db-sync/config/`. Edit `settings.json` for your machine and the files in `databases/` for your remote servers.

On macOS, open the directory with:

```sh
mage-db-sync open-config
```

## Machine settings

Edit `~/.mage-db-sync/config/settings.json`:

```json
{
  "general": {
    "localDomainExtension": ".ddev.site",
    "elasticsearchPort": "9200",
    "databaseLocation": "/Users/you/Databases"
  },
  "ssh": {
    "keyLocation": "/Users/you/.ssh/id_ed25519",
    "passphrase": ""
  },
  "magentoBackend": {
    "adminUsername": "admin",
    "adminPassword": "ChangeThisLocally1!",
    "adminEmailAddress": "dev@example.test"
  }
}
```

Replace `/Users/you` with your actual home directory, such as `/home/you` on Linux. Paths in JSON must be absolute; `~` is not expanded. Create the download directory before running a sync.

| Setting | Purpose |
| --- | --- |
| `general.localDomainExtension` | Added to the project folder name to form the default local hostname. Include the leading dot. |
| `general.elasticsearchPort` | Keep this at `9200`; the current search configuration uses that port. |
| `general.databaseLocation` | Directory for dumps when you download without importing. |
| `ssh.keyLocation` | Full path to the private key. An empty value defaults to `~/.ssh/id_rsa`. |
| `ssh.passphrase` | Passphrase for an encrypted private key, or an empty string. |
| `magentoBackend` | Credentials for the local Magento admin account. The password needs at least eight characters. |

## Remote servers

Add entries to `~/.mage-db-sync/config/databases/production.json` or `staging.json`. Both use the same format:

```json
{
  "databases": {
    "my-shop": {
      "username": "deploy",
      "password": "",
      "server": "ssh.example.com",
      "domainFolder": "shop.example.com",
      "port": 22,
      "externalProjectFolder": "/var/www/shop/current",
      "localProjectFolder": "",
      "localProjectUrl": "shop.ddev.site",
      "wordpress": false,
      "sshKeyName": "id_ed25519"
    }
  }
}
```

`my-shop` is the identifier shown in the project selector. Add another entry for each server. For an unused environment file, use `{"databases": {}}`.

| Field | Purpose |
| --- | --- |
| `username`, `server`, `port` | SSH connection details, not MySQL credentials. |
| `password` | SSH password. Leave empty when using a private key. |
| `domainFolder` | Domain label shown in the selector; also used by the fallback remote directory layout. |
| `externalProjectFolder` | Absolute path to the remote Magento root. Set this for an explicit server path. |
| `localProjectFolder` | Absolute local Magento root. Leave empty to use the directory you run the command from. |
| `localProjectUrl` | Local hostname, such as `shop.ddev.site`. Use no protocol or trailing slash. Overrides the folder name plus domain extension. |
| `wordpress` | Enables the WordPress database option when `true`. |
| `sshKeyName` | Private key filename under `~/.ssh/`. Overrides `ssh.keyLocation` for this server. |
| `externalPhpPath` | Optional full path to the remote PHP executable. Otherwise the tool uses `which php`. |
| `commandsFolder` | Optional directory for [project commands](https://github.com/jellesiderius/mage-db-sync/wiki/Custom-project-configuration#project-commands). |

If `externalProjectFolder` is empty, the tool looks under `domains/<domainFolder>/application/public_html/current` from the SSH login directory.

## Configuration lookup

For each settings or database file, the tool checks the user configuration first, then the installed package's `config/` directory. Keep your own configuration in `~/.mage-db-sync/config/` so package updates do not replace it.

For store URLs and table patterns, use [Project configuration](https://github.com/jellesiderius/mage-db-sync/wiki/Custom-project-configuration). To share server definitions, see [Team configuration](https://github.com/jellesiderius/mage-db-sync/wiki/Team-configuration-sharing).
