# Welcome to my Raspberry Pi wiki!
## GPIO pin header
**!!!ATTENTION!!!**  
Allways Keep in mind, that current of the GPIO pins is limited and should not be exceeded.  
Voltage is also limited. All input pins must not get a voltage higher than 3.3V. 
If a device which needs higher voltage (e.g. 5V) should be connected to the Raspberry Pi use a voltage devider or a level shifter.  
For correct limits please have a look to the official Raspberry Pi web pages.  
![GPIO pin header](https://github.com/StMa-Ha/raspberry-examples/blob/master/GPIO.jpg)
## Enable UART for headless use of Raspberry Pi
Mount image or SD Card and  
add _enable_uart=1_ at the end of file _config.txt_ on the boot partition.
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
(C) Raspberry Pi is a trademark of the Raspberry Pi Foundation.