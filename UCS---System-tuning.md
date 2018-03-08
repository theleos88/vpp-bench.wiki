# Cisco UCS Cpu Layout 

* Cpu information can be found in **_/proc/cpuinfo_**

* An easier way to check the cpu layout:

  * RTE_SDK="/path/to/dpdk/"

  * Run the python script $RTE_SDK/cpu_layout.py which displays a similar output as below.

cores = [0,1,2,3,4,5,8,9,10,11,12,13] 

sockets = [0,1]

|      |Socket 0|Socket 1|
|------|--------|---------|
|Core 0|[0, 24]   |      [12, 36]|
|Core 1  |[1, 25]  |       [13, 37]|
|Core 2  |[2, 26]     |    [14, 38]|
|Core 3 | [3, 27]     |    [15, 39]|
|Core 4  |[4, 28]   |      [16, 40]|
|Core 5  |[5, 29]     |    [17, 41]|
|Core 8  |[6, 30]    |     [18, 42]|
|Core 9  |[7, 31]    |     [19, 43]|
|Core 10 |[8, 32]    |     [20, 44]|
|Core 11 |[9, 33]    |     [21, 45]|
|Core 12 |[10, 34]    |    [22, 46]|
|Core 13 |[11, 35]   |     [23, 47]|

# Network Interfaces
```
Our UCS server has 2 Network  

# Set CPU in performance mode

Warning: This activates turbo boost.

```
#Set CPU in performance mode
sudo cpupower frequency-set -g performance

sleep 2
#Deactivate turbo boost!
echo 1 | sudo tee  /sys/devices/system/cpu/intel_pstate/no_turbo

sleep 2

#Cleaning?
echo 60 | sudo tee /sys/kernel/mm/hugepages/hugepages-1048576kB/nr_hugepages
sudo rm /dev/hugepages/*

sleep 2
```

----
# core pairing

NIC binding

Core and Numa socket

----

# isocpus, tickless, turbo boost

GRUB_CMDLINE_LINUX_DEFAULT="quiet splash isolcpus=9,10,21,22,33,34,45,46 hugepagesz=1GB hugepages=64 default_hugepagesz=1GB"

different option, explain why should not activate

----

# reboot issue

Points to note:
1) sda2 - ext4 format - bios_grub flag
in the beginning
2)sda1 , our ubuntu filesystem.
3) grub should be installed on sda and not sda2 or sda1.
4) Kernel version. Apparently we should either stick to 4.8 version of kernel or update vpp (hoping that dpdk version is new )
17.02 has compilation errors with kernel versions > 4.8 due to some function name changes

Finally, if we make any changes in grub file, please run update-grub command only. Not update-grub2. (Although i have no idea what is the difference)