## Requirements
- [NodeJS](https://nodejs.org/en/) >= 24.0.0
- [Magerun2](https://github.com/netz98/n98-magerun2) >= 5.2.0 & < 8.0.0 (for Magento databases)
- [PHP](https://www.php.net/)

## Optional requirements
- [WP CLI](https://wp-cli.org/#installing) when using WordPress databases

## Installing mage-db-sync

### New Installation (Recommended)
Install directly from npm:

```bash
npm install -g mage-db-sync@latest
```

After installation, the tool will automatically:
- Create `~/.mage-db-sync/config/` directory
- Generate sample configuration files in `~/.mage-db-sync/config/`

### Manual Installation (For Development)
If you want to develop or customize the tool:

1. Clone the repository:
   ```bash
   git clone https://github.com/jellesiderius/mage-db-sync.git
   cd mage-db-sync
   ```

2. Install as a global package:
   ```bash
   npm install -g
   ```

## Configuration

After installation, you'll find sample configuration files in `~/.mage-db-sync/config/`:

### 1. Configure Settings
Edit `~/.mage-db-sync/config/settings.json`:

```bash
# General settings for mage-db-sync
vi ~/.mage-db-sync/config/settings.json
```

### 2. Configure Databases
Edit the database configuration files:

```bash
# For staging databases
vi ~/.mage-db-sync/config/databases/staging.json

# For production databases
vi ~/.mage-db-sync/config/databases/production.json
```