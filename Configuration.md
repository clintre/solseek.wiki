**Note:** Configuration is very limited right now but will grow over the next few versions.

## Create a local config file
### Option 1: Copy template
This will create your config file with the default settings and inline documentation.
```bash
mkdir -p ~/.config/solseek
cp /usr/share/solseek/config ~/.config/solseek/
nano ~/.config/solseek/config
```
### Option 2: Create a config file
You can create the **./config/solseek** folder either in the terminal or via the file manager.
Then create the **config** file and edit it with your favorite editor.
```bash
mkdir -p ~/.config/solseek
nano ~/.config/solseek/config
```

### Available Settings 
Add or modify the keys you wish to use. 
- Language [experimental] Currently only French "fr" and English "en" (default).
  - SS_LANG="en"
- Fastfetch (if installed) Options 0 = disabled, 1 = icons keys (default), 2 = text keys
  - SS_FASTFETCH=1
  - If you are not using a nerd font or having font rendering issues, setting this to 2 will work around the issue.
- Assume Yes for package actions. Options 0 = disabled (default), 1 = enabled 
  - ⚠️ **Warning** if enabled this will add the `-y` flag to all package and flatpak actions. 
  - SS_ASSUMEYES=0