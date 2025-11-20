**Note:** Configuration is very limited right now but will grow over the next few versions.

## Create a local config file
```bash
mkdir -p ~/.config/solseek
cp /usr/share/solseek/config ~/.config/solseek/
nano ~/.config/solseek/config
```
### Available Settings 
- Language [experimental] Currently only French "fr" and English "en" (default).
  - SS_LANG="en"
- Fastfetch (if installed) Options 0 = disabled, 1 = icons keys (default), 2 = text keys
  - SS_FASTFETCH=1
  - If you are not using a nerd font or having font rendering issues, setting this to 2 will work around the issue.