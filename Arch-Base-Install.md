Make a usb installer for Arch Linux.

Plug in to PC and boot to USB drive.

## Initial setup and wifi connection

Launch `iwctl` program and connect to wifi network.

```bash
# Longer version:
device list
station wlan0 scan
station wlan0 get-networks
station wlan0 connect <SSID>

# Shorthand version:
iwctl --passphrase <PASSWORD> station wlan0 connect <SSID>
```

```bash
loadkeys uk
```

```bash
timedatectl set-ntp true
```

## Disk partitioning

### Set the partitions as so:
```bash
/dev/sda1    2048       +1M    BIOS Boot
/dev/sda2    4096       +1G    Linux Swap
/dev/sda3    2101248    ...    Linux Filesystem
```

Enter following commands:
```bash
mkfs.ext4 /dev/sda3
mkswap    /dev/sda2
swapon /dev/sda2
mkfs.fat -F32 /dev/sda1 (for EFI system)
```

## Mounting to system for installation

```bash
mount /dev/sda3 /mnt
```

```bash
pacstrap /mnt base linux linux-firmware
```

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

```bash
arch-chroot /mnt
```

```bash
ln -sf /usr/share/zoneinfo/Europe/London /etc/localtime
```

```bash
hwclock --systohc
```

```bash
pacman -S nano 
```