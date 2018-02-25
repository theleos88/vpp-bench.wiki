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