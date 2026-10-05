### Solseek Wiki - Dev Information
[Home](https://codeberg.org/clintre/solseek/wiki) | [FAQ](https://codeberg.org/clintre/solseek/wiki/FAQ-%E2%80%90-Common-Questions) | [Configuration](https://codeberg.org/clintre/solseek/wiki/Configuration) | [Custom Updates](https://codeberg.org/clintre/solseek/wiki/Custom-Update-Script) | [Dev Info](https://codeberg.org/clintre/solseek/wiki/Dev-Information)

This is very much a work in progress!

## Data Structure for FZF listing
W use a key|Text approach to the FZF listing and the format is crucial. The structure for the main menus and package lists differs slightly, as with the package list we need to show the status of the package. The single "|" is the crucial part.

## For menu items
Found in the [menus](https://github.com/clintre/solseek/blob/main/package/share/solseek/menus) file the structure is simple. 
Unique key ex. `AMM_LST_PA` followed by the localized variable for the text. `AMM_LST_PA|$ACT_MAIN_SECPKGLST`

## For packages
We create cache files, one that is for all packages and another for the installed packages.

We again use a similar method. The key is the id that would be used to install, which may or may not be the same as the text/name. For example with Flatpak the id would be `com.brave.Browser` and the name `Brave` while with an eopkg, both are `brave`. We separate them with the "|" still to keep the proper structure and allow formatting to show the install state.

Structure / Format for **Non-Installed** Packages: `packageid|◯ packagename`
Structure / Format for **Installed** Packages: `packageid|\033[32m⬤ packagename\033[0m`

## Creating Themes

**Name Structure:** _themename_.theme (example tokyo-night.theme)

**Package Location:** `/package/share/solseek/themes`

**Variables**
- `SS_COLOR_BASE` The closest 255 number to the main color of the theme. Used for limited TTY use.
- `SS_FZF_COLORS` The main UI theme using FZF theme settings. 
- `SS_THCLR_x` Terminal color overrides (see example) to help the non FZF areas closely match the FZF UI. This also helps with text areas that FZF misses in some cases.

**Example:** `tokyo-night.theme`
```bash
SS_COLOR_BASE=111
SS_FZF_COLORS="fg:#c0caf5,bg:#1a1b26,hl:#f7768e,fg+:#c0caf5,bg+:#292e42,hl+:#f7768e,info:#e0af68,prompt:#7aa2f7,pointer:#9ece6a,marker:#9ece6a,spinner:#bb9af7,header:#7aa2f7"

# To disable terminal theme set to 0
SS_GLOBAL_THEME=1

SS_THCLR_11="#1a1b26" # Color 11: Background
SS_THCLR_10="#c0caf5" # Color 10: Foreground

SS_THCLR_0="#414868"  # Color 0: Black
SS_THCLR_1="#f7768e"  # Color 1: Red
SS_THCLR_2="#9ece6a"  # Color 2: Green
SS_THCLR_3="#e0af68"  # Color 3: Yellow
SS_THCLR_4="#7aa2f7"  # Color 4: Blue
SS_THCLR_5="#bb9af7"  # Color 5: Magenta
SS_THCLR_6="#7dcfff"  # Color 6: Cyan
SS_THCLR_7="#a9b1d6"  # Color 7: White
SS_THCLR_8="#414868"  # Color 8: Bright Black
```



