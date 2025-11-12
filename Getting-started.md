### Prerequisites

Before starting, ensure you have:
- [Installed](https://github.com/jellesiderius/mage-db-sync/wiki/Installation) mage-db-sync
- [Configured](https://github.com/jellesiderius/mage-db-sync/wiki/Configuring-settings-and-databases) your settings and databases

---

## Usage

### Step 1: Start the Sync

Run the following command in your terminal:

```bash
mage-db-sync start
```

Follow the interactive prompts to select your desired

---

### Step 2: Wait for Completion

The tool will automatically handle the selected operation. Depending on your choice:

**Download Only**
- Database files are downloaded to your configured location
- No changes are made to your local environment

**Download & Import**
- Database is downloaded from the remote server
- Automatically imported to your local environment
- Configuration is applied (URLs, admin users, etc.)

**Processing Time:** Varies based on database size and connection speed. Perfect time for a coffee break! ☕

---

### Step 3: Completion

Once finished, mage-db-sync displays a success message in the terminal indicating:
- Database download status
- Import completion (if applicable)
- Configuration results

---

### Step 4: Ready to Use

Your local development environment is now ready with:
- Fresh database from production/staging
- Configured local URLs
- Admin user credentials
- Development-ready settings

---

## What Happens Behind the Scenes?

1. **Connection** - SSH connection to remote server
2. **Export** - Database dump created on remote server
3. **Download** - Database transferred to your local machine
4. **Import** (optional) - Database imported to local MySQL
5. **Configuration** (optional) - URLs, admin users, and settings updated
6. **Cleanup** - Temporary files removed

---

## Troubleshooting

**Connection Issues**
- Verify SSH credentials in configuration
- Check server accessibility and port settings

**Import Errors**
- Ensure local MySQL is running
- Verify database permissions
- Check available disk space

**Configuration Problems**
- Review `settings.json` configuration
- Confirm database connection details
- Validate file paths and permissions