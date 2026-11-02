Use Node.js 24 or newer. Fork the [repository](https://github.com/jellesiderius/mage-db-sync), then clone your fork and create a branch:

```sh
git clone https://github.com/YOUR_USERNAME/mage-db-sync.git
cd mage-db-sync
git switch -c my-change
npm ci
npm link
```

`npm ci` installs the locked dependencies and builds the TypeScript source. `npm link` makes your local version available as `mage-db-sync`.

## Development

```sh
npm run watch
```

Run the CLI from a separate terminal in a local Magento project. Use a disposable local database for import testing.

| Directory | Contents |
| --- | --- |
| `src/controllers/` | CLI command handlers. |
| `src/questions/` | Interactive prompts. |
| `src/tasks/` | Download, import and configuration steps. |
| `src/services/` | Configuration, SSH, validation and other shared services. |
| `src/core/` | Service container and task factory. |
| `config/` | Sample configuration and strip presets. |
| `scripts/` | Installation, migration and package verification. |
| `dist/` | Generated JavaScript. Edit `src/` instead. |

## Before opening a pull request

```sh
npm run prepublishOnly
npm audit
```

`prepublishOnly` runs lint, builds the source, packs the package and verifies an installation with production dependencies only.

Test the workflow you changed, including relevant failure cases. In the pull request, explain the problem, the change and how you tested it. Use TypeScript, four-space indentation and the existing service structure. Keep credentials and database dumps out of commits and logs.

For bug reports, include the tool version, Node.js version, local environment and the error message. Remove passwords, hostnames and customer data from shared output. Open a report through [GitHub Issues](https://github.com/jellesiderius/mage-db-sync/issues).
