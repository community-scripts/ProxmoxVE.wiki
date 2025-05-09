This has been asked several times so I'll list the steps to undo autologin.
If you don't set a root password first, you will not be able to login to the container again, ever.

# Debian / Ubuntu:
## 1. set the root password 
```bash
sudo passwd root
```

## 2. Remove Autologin
**remove** ```--autologin root``` **from** ```/etc/systemd/system/container-getty@1.service.d/override.conf```

## 3. Reboot Machine
```bash 
reboot
```

-----

# Alpine: 
## 1. set the root password 
```bash
passwd root
```

## 2. Remove Autologin
```bash
rm -rf /etc/local.d/autologin.start 
```

## 3. Reboot Machine
```bash 
reboot
```