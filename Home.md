### Solseek Wiki - Home
[Home](https://codeberg.org/clintre/solseek/wiki) | [FAQ](https://codeberg.org/clintre/solseek/wiki/FAQ-%E2%80%90-Common-Questions) | [Configuration](https://codeberg.org/clintre/solseek/wiki/Configuration) | [Custom Updates](https://codeberg.org/clintre/solseek/wiki/Custom-Update-Script) | [Dev Info](https://codeberg.org/clintre/solseek/wiki/Dev-Information)

If you need help, have ideas, or want to contribute, please let me know by opening [an issue](https://codeberg.org/clintre/solseek/issues).

## Getting Started
### Installing
- Requirements: fzf, appstream, packagekit (taken care of by install)
```
sudo eopkg it solseek
```

### Recommendations
- Use Nerd Font for the overall best experience. Newer fonts like Adwaita Mono will often work as well. Not required. Solus has font-firacode-nerd in the repo which is a nice font or many more are available [here](https://www.nerdfonts.com/).
- Set the default terminal size to at least 125x30 for the best experience. Wider is better for the information pane.

## Usage
### Launching Solseek
  - Desktop menu entry Solseek
  - Terminal `solseek`
### Navigation
  - Keyboard
    - <kbd>↓</kbd><kbd>↑</kbd> for navigation
    - <kbd>ENTER</kbd> to select menu entry
    - <kbd>ESC</kbd> or <kbd>CTRL</kbd>+<kbd>C</kbd> to go back
    - <kbd>SHIFT</kbd>+<kbd>TAB</kbd> to select multiple items (<kbd>ENTER</kbd> to execute action)
  - Mouse / Touchpad
    - Scroll up/down
    - Single left click to view entry
    - Double left click to execute/select entry
    - <kbd>CTRL</kbd>+left click to select multiple items
### EOPKG Wrapper / Advanced Upater
**Wrapper**

Solseek wraps eopkg from the command line. You can use the normal eopkg commands through the solseek command.
Example `solseek history` = `eopkg history`

**Advanced Updater**

When calling `solseek up` it will update both eopkg and flatpak.

When calling `solseek up -e `it will update everything that is installed. (eopkg, flatpak, snap, distrobox, and firmware)


## Troubleshooting
### Lists not populating correcty
Start Solseek with the clear cache flag
`solseek -cc`

### Debug Information
To help troubleshoot run with the --debug
`solseek --debug`