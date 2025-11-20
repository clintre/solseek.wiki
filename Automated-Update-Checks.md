Automated checking updates for Solus and flatpak packages
### Systemd Service / Timer
💡 **Recommended method**
We create this as a user-level systemd service and timer. This would allow you to receive update notifications for both Solus and Flatpak without the need for Discover or Gnome Software.

**Create systemd user directory**
```bash
mkdir -p ~/.config/systemd/user
```
**Create the solseek-uc service**
```bash
nano ~/.config/systemd/user/solseek-uc.service
```
**Add the following and save**
```bash
[Unit]
Description=Run solseek check updates

[Service]
Type=oneshot
ExecStart=/usr/bin/solseek -cu

[Install]
WantedBy=default.target
```
**Create the solseek-uc timer**
```bash
nano ~/.config/systemd/user/solseek-uc.timer
```
**Add the following and save**
```bash
[Unit]
Description=Run solseek-uc.service every hour

[Timer]
OnCalendar=hourly
Persistent=true

[Install]
WantedBy=timers.target
```
**Reload the deamon to pick up the new service and timer files and enable both**
```bash
systemctl --user daemon-reload
systemctl --user enable --now solseek-uc.timer
systemctl --user enable solseek-uc.service
```
**You can verify the timer has been enabled by running the following...**
```bash
systemctl --user list-timers
```

***

### Login Script Method
Create the script...
```bash
mkdir -p ~/.scripts
nano ~/.scripts/solseek-uc.sh
```
Add the following...
```bash
#!/bin/sh

## Short delay after login
sleep 60

## Keep alive loop
while true
do

## Call solseek built-in update check for eopkg and flatpak
## This handles notifications as well
solseek -cu

## Check for updates every x seconds. Change to desired frequency
sleep 3600
done

exit 0
```
Make the script executable
```bash
chmod +x ~/.scripts/solseek-uc.sh
```
Add script to your autostart for your desktop.