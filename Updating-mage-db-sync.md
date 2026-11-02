Update to the latest npm release:

```sh
mage-db-sync self-update
```

If self-update fails, install the latest version directly:

```sh
npm install -g mage-db-sync@latest
```

Check the installed version:

```sh
mage-db-sync --version
```

User configuration in `~/.mage-db-sync/config/` is preserved. Keep backups of custom files stored inside the npm package directory.

See the [release notes](https://github.com/jellesiderius/mage-db-sync/releases) for changes.
