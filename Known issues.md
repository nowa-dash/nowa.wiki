# Known Issues

## 1. Changing the language / locale

**Symptoms:** `warning: locale not supported. C.UTF-8` message, or the system language doesn't change after setting a locale.

**Likely cause:** the locale set in `/etc/locale.conf` was never enabled in `/etc/locale.gen` and generated. Locale on Arch Linux is controlled by two files:

- `/etc/locale.gen` - lists which locales are generated. Lines for each locale are commented out until you enable them.
- `/etc/locale.conf` - sets the default locale for the system (`LANG=`).

**Fix:** set (or change) the locale:

```sh
# 1. Enable the locale(s) you want in /etc/locale.gen
#    (here: uncomment the en_US.UTF-8 line)
sudo sed -i 's/^#en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen

# 2. Generate the enabled locales
sudo locale-gen

# 3. Set the default in /etc/locale.conf, e.g.:
echo 'LANG=en_US.UTF-8' | sudo tee /etc/locale.conf
```

Then log out and back in (or reboot) for the new locale to take effect.
