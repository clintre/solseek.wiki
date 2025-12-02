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
- Language [experimental] 
  - **Options**: Currently only French "fr" and English "en" (default).
  - **Key**: SS_LANG="en"
- Fastfetch (if installed)
  - **Options**: 0 = disabled, 1 = icons keys (default), 2 = text keys
  - **Note** If you are not using a nerd font or having font rendering issues, setting this to 2 will work around the issue.
  - **Key**: SS_FASTFETCH=1
- Assume Yes for package actions.
  - ⚠️ **Warning** if enabled this will add the `-y` flag to all package and flatpak actions. 
  - **Options**: 0 = disabled (default), 1 = enabled 
  - **Key**: SS_ASSUMEYES=0
- Use local eopkg index file to build cache for Solseek package list. 
  - ⚠️ **Warning** This is experimental at this time. 
  - **Options**: 0 = disabled (default), 1 = enabled 
  - **Note** If the local index file is missing, this will fallback to online source.
  - **Key**: SS_EOPKG_LCACHE=0
