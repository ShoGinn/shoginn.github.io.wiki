# My Setup for Headless Debian Raspberry Pi

I use the lite image for Debian.

## My config stuff

Disable all wifi and modem manager stuff
```
sudo systemctl disable wpa_supplicant && sudo systemctl disable bluetooth && sudo systemctl disable hciuart && sudo systemctl disable ModemManager.service
```