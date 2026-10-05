### Solseek Wiki - Configuration
[Home](https://codeberg.org/clintre/solseek/wiki) | [FAQ](https://codeberg.org/clintre/solseek/wiki/FAQ-%E2%80%90-Common-Questions) | [Configuration](https://codeberg.org/clintre/solseek/wiki/Configuration) | [Custom Updates](https://codeberg.org/clintre/solseek/wiki/Custom-Update-Script) | [Dev Info](https://codeberg.org/clintre/solseek/wiki/Dev-Information)

**Note:** Configuration is very limited right now but will grow over the next few versions.

## Create a local config file
**Option 1: Soleek**

1. Open Solseek
2. Go to Tools -> Configuration

This will copy the default config and open it in an editor.

**Option 2: Copy template**

This will create your config file with the default settings and inline documentation.
```bash
mkdir -p ~/.config/solseek
cp /usr/share/solseek/config ~/.config/solseek/
nano ~/.config/solseek/config
```
**Option 3: Create a config file**

You can create the **./config/solseek** folder either in the terminal or via the file manager.
Then create the **config** file and edit it with your favorite editor.
```bash
mkdir -p ~/.config/solseek
touch ~/.config/solseek/config
```
## Editing Config

**Option 1: Soleek**

1. Open Solseek
2. Go to Tools -> Configuration

**Option 2: Favorite Editor**

Open ~/.config/solseek/config in your favorite editor

## Available Settings 
Add or modify the keys you wish to use.

```bash
## Config Override Options
## Lines that start with # are not used

## Overrides auto language setting
## SS_LANG="en"

## Fastfetch Options - If fastfetch is installed
## 0 = disabled / uses built-in fetch
## 1 = color icon key
## 2 = color text key
## 3 = color icon and key
## 4 = icon key
## 5 = text key
## 6 = icon and key
## If not using a nerd font or having issues with the key icons displaying, set to 2
SS_FASTFETCH=1

## Fastfetch Custom Config
## Use your own config file. Please note that logos do not properly render
## Will override Fastfetch Options. If config not found, fallsback to built-in fetch
#SS_FASTFETCH_CONF="/path/to/your/fastfetch_config.jsonc"

## Set Menu Style
## 1 = Compact Menu (default) | 2 = Expanded Menu
SS_MAINMENU=1

## Set Theme
## Changes color set of Solseek
## Default: "solus" (terminal with Solus accents)
## For options see: https://codeberg.org/clintre/solseek/wiki/Configuration#themes
SS_THEME="solus"

## Default terminal based editor for config files
## Must be installed
## Default "nano"
SS_EDITOR="nano"

## Auto say yes on package and flatpak actions.
## Warning this will add the flag -y to updates, installs, and other eopkg and flatpak actions
## 0 = disabled (default) | 1 = enabled
SS_ASSUMEYES=0

## Days between Clean the eopkg cache
## This will run sudo eopkg dc if it had not been run for the days set below. Runs prior to an an update using solseek
## 0 = disabled (default) | # > 0 = days
SS_EOPKG_CLEAN_DAYS=0

## Disable Solseek check for updates on launch and in the background if the service is enabled.
## 0 = update checking enabled (default) | 1 = disabled
SS_DISABLE_UPCHK=0

## Auto say yes on package and flatpak actions.
## Note: Only is Update Checks are enabled
## 0 = disabled | 1 = enabled (default) | 2 = service checks only
SS_NOTIFCATIONS=1

## Disable using local eopkg index file for cache
## Warning: This will slow down the loading
## 0 = local cache enabled (default) | 1 = disable
## Note: If eopkg-index.xml is missing it will fallback to online
SS_EOPKG_DCACHE=0

## Display -devel and/or -dbginfo packages
## Default both -devel and -dbginfo packaes are filtered
## Note: Installed -devel / -dbginfo packages will show even if disabled
## 0 = hide (default) | 1 = display
SS_DISP_DEVEL=0
SS_DISP_DBGINFO=0

## Custom Update Script
## Allows user to use a custom bash script for updating other tools, like brew and AppImages
## Must be a properly formatted bash script
## If set, Custom will be an option in the Solseek Update Menu
# /path/to/customscript.sh

```

## Themes
Built-in themes

**Notes**
- Theming is still a work in progress.
- Theme support may vary based on which terminal emulator is being used.
- Best practice is to use a light theme for a light terminal theme and dark for a dark terminal theme. 

Want to submit a theme? Check out our [Creating Themes](https://codeberg.org/clintre/solseek/wiki/Dev-Information#creating-themes) guide.

### Dark Themes
**catppuccin-frappe**

![](https://codeberg.org/clintre/solseek/raw/branch/main/demo/catppuccin-frappe.png)

**catppuccin-macchiato**

![](https://codeberg.org/clintre/solseek/raw/branch/main/demo/catppuccin-macchiato.png)

**catppuccin-mocha**

![](https://codeberg.org/clintre/solseek/raw/branch/main/demo/catppuccin-mocha.png)

**dracula**

![](https://codeberg.org/clintre/solseek/raw/branch/main/demo/dracula.png)

**github-dark**

![](https://codeberg.org/clintre/solseek/raw/branch/main/demo/github-dark.png)

**gruvbox**

![](https://codeberg.org/clintre/solseek/raw/branch/main/demo/gruvbox.png)

**material-dark**

![](https://codeberg.org/clintre/solseek/raw/branch/main/demo/material-dark.png)

**monokai**

![](https://codeberg.org/clintre/solseek/raw/branch/main/demo/monokai.png)

**nord**

![](https://codeberg.org/clintre/solseek/raw/branch/main/demo/nord.png)

**solarized-dark**

![](https://codeberg.org/clintre/solseek/raw/branch/main/demo/solarized-dark.png)

**tokyo-night**

![](https://codeberg.org/clintre/solseek/raw/branch/main/demo/tokyo-night.png)

### Light Themes

**catppuccin-latte**

![](https://codeberg.org/clintre/solseek/raw/branch/main/demo/catppuccin-latte.png)

**github-light**

![](https://codeberg.org/clintre/solseek/raw/branch/main/demo/github-light.png)

**material-light**

![](https://codeberg.org/clintre/solseek/raw/branch/main/demo/material-light.png)

**solarized-light**

![](https://codeberg.org/clintre/solseek/raw/branch/main/demo/solarized-light.png)

