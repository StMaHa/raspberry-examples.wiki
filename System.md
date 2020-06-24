## Isolation of CPU cores
> Core 1 = 0  
> Core 2 = 1  
> Core 3 = 2  
> Core 4 = 3 

Adding '_isolcpus=2,3_' to '_/boot/cmdline.txt_' will isolate core 3 and 4.  
To verify call:  
* cat /sys/devices/system/cpu/isolated  _# will show isolted cpus_
* htop  _# will show two lazy cpus_