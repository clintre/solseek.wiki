### Solseek Wiki - FAQ
[Home](https://codeberg.org/clintre/solseek/wiki) | [FAQ](https://codeberg.org/clintre/solseek/wiki/FAQ-%E2%80%90-Common-Questions) | [Configuration](https://codeberg.org/clintre/solseek/wiki/Configuration) | [Custom Updates](https://codeberg.org/clintre/solseek/wiki/Custom-Update-Script) | [Dev Info](https://codeberg.org/clintre/solseek/wiki/Dev-Information)

# Common Questions

### Can I replace Discover or Gnome Software with Solseek

Can you? Yes. Should you? That will depend on your setup. For most environments you can certainly use Solseek instead of either. You can enable Solseek automated update checks and notifications. 

What it will not check or even update is KDE addons. If you are on KDE and use extensions/addons, those use a different packagemanagement that does not have a cli endpoint that we can check or install updates. Beyond that, Solseek can handle all system packages, flatpak, snap, firmware, and even distrobox updates.

I would recommend first disabling update notifications in Discover/Gnome Software and using Solseek as your only package manager for a period of time before taking the step to remove them.

Worst case you can always reinstall them.

### What is the difference between the Package/Flatpak lists and Desktop Apps?

The Package and Flatpak lists are a raw pull using eopkg/flatpak commands and have more limited search capabilities. However, in the case of the Package list, you can find command-line (non-desktop) tools, like "fzf" for example. Desktop Apps uses the appstream catalog to provide a much more robust search capability and will accurately match more apps to a search like "music".

### What could cause issues with Flatpak or package installs, etc?

Solseek is primarily a wrapper for the native tools, and if there are problems with the individual systems, then Solseek will have problems. Solseek tries to work around potential issues but cannot overcome everything.

The first thing to run if you are having issues with Flatpak is: `flatpak repair`. This will verify and resolve issues if found.

The most common issue with Flatpak is often if the user has multiple repositories setup or if they have both a system and user repository setup.
You can check by running the command `flatpak remotes` to see your configuration. If you do have a user repository, you can convert the apps installed from it to the system repository and remove it, if you wish.

With eopkg, you can often run the commands to check for issues and clean up the eopkg environment.
`sudo eopkg check` - check and verify packages
`sudo eopkg dc` - deletes local cache
`sudo eopkg ur -f` - update local repo files

### Why am I asked for password to install or update?

While Discover and Gnome Software Center use packagekit to perform updates and install/remove, Solseek being a command line tool uses the native command-line tool eopkg. In testing packagekit had some issues performing updates using pkcon update command. The native eopkg has shown to be more reliable for Solseek needs. I will continue to evaluate if that changes or if there is a way to overcome the issues I found with packagkit and pkcon.
