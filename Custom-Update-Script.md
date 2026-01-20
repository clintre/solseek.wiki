## Overview

Creating and setting a custom update script will allow a user to update packages that are not managed by Solseek, such as Homebrew, AppImages, etc. This would also be the place to add any post-update calls that a user may want to run.

## Create a Script

Only bash scripts are supported.

Create a new bash script and place it somewhere that your user account has access. **Example:** ~/Scripts

Example Script
```bash
#!/bin/bash
OUTDATED=$(brew outdated)

if [ -z "$OUTDATED" ]; then
    echo "Everything is up to date! No upgrades needed."
else
    echo "The following packages are outdated:"
    echo "$OUTDATED"
    echo "------------------------------------"
    
    echo "Starting upgrade..."
    brew upgrade
    
    echo "Cleaning up old versions..."
    brew cleanup
    
    echo "Update complete!"
fi
# other updates or clean ups
```
## Add Script Path to Config

ℹ️ See [Configuration](https://github.com/clintre/solseek/wiki/Configuration) for help

Open config `~/.config/solseek/config`

Set `SS_CUST_UPDATE` to the path of the script

**Example:**
`SS_CUST_UPDATE="/home/ce/scripts/myupdatescript.sh"`