# My Raspberry Pi notes!
## GPIO pin Header
**!!!ATTENTION!!!**  
Allways keep in mind, that the current of the GPIO pins is limited and should not be exceeded.  
Also the voltage of the GPIO pins is limited. The voltage of an input pin must not exceed 3.3V.  
If a device, which needs higher voltage (e.g. 5V), should be connected to the Raspberry Pi, please use a voltage devider or a level shifter.  
For the correct limits please have a look to the official Raspberry Pi web pages.  
![GPIO pin header](https://github.com/StMa-Ha/raspberry-examples/blob/master/GPIO.jpg)
## Enable UART for headless use of Raspberry Pi
Mount image or SD Card and  
add _enable_uart=1_ at the end of file _config.txt_ on the **boot** partition.
```bash
sudo nano config.txt
```
## Mount Image
```bash
pi@raspberry:~ $ fdisk -l 2019-09-26-raspbian-buster-full.img

Device                               Boot  Start      End  Sectors  Size Id Type
2019-09-26-raspbian-buster-full.img1        8192   532479   524288  256M  c W95 FAT32 (LBA)
2019-09-26-raspbian-buster-full.img2      532480 13303807 12771328  6.1G 83 Linux
```
* 1st (boot) partition 512 * 8192 = 4194304
* 2nd (root) partition 512 * 532480 = 272629760
```bash
pi@raspberry:~ $ sudo mkdir /mnt/img1
pi@raspberry:~ $ sudo mkdir /mnt/img2
pi@raspberry:~ $ sudo mount -v -o offset=4194304 -t vfat 2019-09-26-raspbian-buster-full.img /mnt/img1
pi@raspberry:~ $ sudo mount -v -o offset=272629760 -t ext4 2019-09-26-raspbian-buster-full.img /mnt/img2
```
## Isolation of CPU cores
> Core 1 = 0  
> Core 2 = 1  
> Core 3 = 2  
> Core 4 = 3 

Adding '_isolcpus=2,3_' to '_/boot/cmdline.txt_' will isolate core 3 and 4.  
To verify call:  
* cat /sys/devices/system/cpu/isolated  _# will show isolted cpus_
* htop  _# will show two lazy cpus_

## Setup XFCE4 on Raspberry Pi
To be able to use network (LAN/WIFI) and bluetooth on the XFCE4 desktop, the network-manager-gnome and blueman are needed.
To make them work and to see the icons on the menu disable the client dhcp (dhcpcd).
```bash
pi@raspberry:~ $ sudo apt update && sudo apt -y upgrade
pi@raspberry:~ $ sudo apt remove lx*
pi@raspberry:~ $ sudo apt -y install xfce4 xfce4-goodies network-manager-gnome blueman menulibre
pi@raspberry:~ $ sudo systemctl disable dhcpcd
```
Additionally I need the following tools:
```bash
pi@raspberry:~ $ sudo apt -y install gddrescue gparted
```
A speedy remote desktop client (NX uses SSH):
```bash
sudo apt-get -y install x2goclient
```
and its server:
```bash
sudo apt-get -y install x2goserver x2goserver-xsession
```