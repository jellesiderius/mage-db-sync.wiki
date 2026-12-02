Create `.mage-db-sync-config.json` in your local Magento root. Run `mage-db-sync start` from that directory so both download and import steps read the project configuration.

## Store URLs

Use `core_config_data` to set values after import. Key `0` is the default scope; other keys are store view IDs. Store IDs that do not exist in the imported database are skipped.

```json
{
  "core_config_data": {
    "0": {
      "web/unsecure/base_url": "https://shop.ddev.site/",
      "web/secure/base_url": "https://shop.ddev.site/"
    },
    "2": {
      "web/unsecure/base_url": "https://shop-en.ddev.site/",
      "web/secure/base_url": "https://shop-en.ddev.site/"
    }
  },
  "databaseStripDevelopment": "custom_log custom_queue_*"
}
```

Use full URLs with a trailing slash here. The corresponding hostnames must also resolve to your local project.

## Additional table stripping

`databaseStripDevelopment` adds table names or wildcard patterns to the `stripped` and `keep customer data` presets when you also import the database locally. Separate patterns with spaces.

This setting is not applied to download-only runs, custom selections or full dumps.

### Full dumps with project tables stripped (2.3.2+)

Set `databaseStripFull` to offer the additional preset `full, strip project tables`:

```json
{
  "databaseStripFull": "custom_log custom_queue_*"
}
```

This preset includes all other data and exports only the structure of the listed tables. It works for both local imports and download-only runs. The ordinary `full` and `full and human readable` presets continue to include all table data.

You can also combine `default` and `custom` lists, as with `databaseStripDevelopment`:

```json
{
  "databaseStripFull": {
    "default": ["custom_log"],
    "custom": ["custom_queue_*"]
  }
}
```

The additional preset is hidden when no table names or patterns are configured.

## WordPress multisite

Add `wordpress_domains` to the same file to map WordPress blog IDs to local hostnames:

```json
{
  "wordpress_domains": {
    "1": "shop.ddev.site",
    "2": "blog.ddev.site"
  }
}
```

Use hostnames without a protocol. If no mapping is provided, the tool attempts to use Magento's `wordpress/multisite/blog_id` settings.

## Project commands

Set `commandsFolder` in a server definition to a path such as `commands/my-shop`. The current CLI resolves it relative to the installed package's `config/databases/` directory, not the user configuration directory.

On macOS, `mage-db-sync open-folder` opens the package directory. Create the command directory there:

```text
config/databases/commands/my-shop/
├── database.txt
└── magerun2.txt
```

- `database.txt` contains SQL statements. Use double quotes for string values and end each statement with a semicolon.
- `magerun2.txt` contains complete shell commands. End each command with a semicolon. For DDEV, use `ddev exec magerun2` as the command prefix.

Select `yes` when asked to run project commands. They run during local Magento configuration. Keep copies outside the npm package directory, as an update can replace that directory.
