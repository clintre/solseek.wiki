### Solseek Wiki - Custom Updates
[Home](https://codeberg.org/clintre/solseek/wiki) | [FAQ](https://codeberg.org/clintre/solseek/wiki/FAQ-%E2%80%90-Common-Questions) | [Configuration](https://codeberg.org/clintre/solseek/wiki/Configuration) | [Custom Updates](https://codeberg.org/clintre/solseek/wiki/Custom-Update-Script) | [Dev Info](https://codeberg.org/clintre/solseek/wiki/Dev-Information)

# Overview

Creating and setting a custom update script will allow a user to update packages that are not managed by Solseek, such as Homebrew, AppImages, etc. This would also be the place to add any post-update calls that a user may want to run.

## Create a Script

Only bash scripts are supported.

Create a new bash script and place it somewhere that your user account has access. **Example:** ~/Scripts

[Examples Below](#examples--snippets)

## Add Script Path to Config

ℹ️ See [Configuration](https://github.com/clintre/solseek/wiki/Configuration) for help

Open config `~/.config/solseek/config`

Set `SS_CUST_UPDATE` to the path of the script

**Example:**
`SS_CUST_UPDATE="/home/ce/scripts/myupdatescript.sh"`

## Examples / Snippets

### AppImage Updates
This example uses the flatpak Gear Lever's cli options to check and then perform updates if available.
```bash
#!/bin/bash

if flatpak info "it.mijorus.gearlever" &> /dev/null; then
    echo "AppImage Updates - Gear Lever"

    GEARLEVER_CMD="flatpak run it.mijorus.gearlever"

    $GEARLEVER_CMD --list-updates | while read -r line; do
        # Check if an update is available
        if [[ "$line" == *"Update available"* ]]; then

            # Extract the path
            app_path=$(echo "$line" | sed 's/.*] *//')

            # Extract the App Name
            app_name=$(echo "$line" | sed 's/ *\[.*//')

            if [ -n "$app_path" ]; then
                echo "--------------------------------------------------"
                echo "Updating: $app_name"
                echo "Path: $app_path"

                # Pipe 'yes' TO AUTO-CONFIRM THE (y/N) PROMPT
                yes | $GEARLEVER_CMD --update "$app_path"
            fi
        fi
    done

    echo "AppImage update check complete."
fi
```
Brew Update
```bash
#!/bin/bash
BREWOD=$(brew outdated)

if [ -z "$BREWOD" ]; then
    echo "Everything is up to date! No upgrades needed."
else
    echo "The following packages are outdated:"
    echo "$BREWOD"
    echo "------------------------------------"
    
    echo "Starting upgrade..."
    brew upgrade
    
    echo "Cleaning up old versions..."
    brew cleanup
    
    echo "Update complete!"
fi
```
