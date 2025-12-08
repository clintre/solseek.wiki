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

## Available Settings 
Add or modify the keys you wish to use.
 
### Language

`SS_LANG`

⚠️ experimental

**Available Options**
- **en** = English (default)
- **fr** = French

**Usage**
`SS_LANG="en"`
 
### Fastfetch (if installed)

`SS_FASTFETCH`

**Note** If you are not using a nerd font or having font rendering issues, setting this to 2 will work around the issue.
**Available Options**
- **0** = disabled
- **1** = icons keys (default)
- **2** = text keys

**Usage**
`SS_FASTFETCH=1`
 
### Use Local eopkg cache

`SS_EOPKG_LCACHE`

⚠️ experimental

**Note** If the local index file is missing, this will fallback to the online source.
**Available Options**
- **0** = disabled (default)
- **1** = enabled

**Usage**
`SS_EOPKG_LCACHE=0`
 
### Assume Yes for package action

`SS_ASSUMEYES`

⚠️ **Warning** if enabled this will add the `-y` flag to all package and flatpak actions.
**Available Options**
- **0** = disabled (default)
- **1** = enabled

**Usage**
`SS_ASSUMEYES=0`
 
### Theme

`SS_THEME`

**Available Options**
- **solus**: Solus color theme (default)
- **base**: Simple dark theme

**Usage**
`SS_THEME="solus`
 
### Default Editor

`SS_EDITOR`

**Available Options**
- **nano** (default)
- Any terminal-based editor installed

**Usage**
`SS_EDITOR="nano`