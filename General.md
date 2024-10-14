## Contents
1. [Arch Linux LXC](#Arch-Linux-LXC)
    - [Initial setup](#initial-setup)
    - [Troubleshooting](#troubleshooting)


## Arch Linux LXC
### Initial setup
```
> pacman-key --init
> pacman-key --populate archlinux
> pacman-key --refresh-keyss.pool.sks-keyservers.net

> pacman -Sy archlinux-keyring

> pacman -S --needed git base-devel docker docker-compose neovim

## user setup
> useradd -m -G wheel admin
> passwd admin

## uncomment wheel line
> visudo

> pacman -Syu
> reboot

start and enable docker
```

### Troubleshooting

**if getting shim error with docker containers**

in proxmox: datacenter > nodes > pve > shell

```
> vi /etc/pve/lxc/<id>
```
add
```
lxc.apparmor.profile: unconfined
lxc.cap.drop:
lxc.cgroup2.devices.allow: c 10:200 rwm
lxc.mount.entry: /dev/net dev/net none bind,create=dir
lxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file
```