Automated checking updates for Solus and flatpak packages
### Systemd Service / Timer
Coming soon in 0.4.0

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