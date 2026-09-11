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



