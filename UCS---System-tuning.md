2. Set CPU in performance mode

Warning: This activates turbo boost. Remember to change
sudo cpupower frequency-set -g performance

3. Deactivate turbo boost

echo 1 | sudo tee  /sys/devices/system/cpu/intel_pstate/no_turbo
----

Points to note:
1) sda2 - ext4 format - bios_grub flag
in the beginning
2)sda1 , our ubuntu filesystem.
3) grub should be installed on sda and not sda2 or sda1.
4) Kernel version. Apparently we should either stick to 4.8 version of kernel or update vpp (hoping that dpdk version is new )
17.02 has compilation errors with kernel versions > 4.8 due to some function name changes

Finally, if we make any changes in grub file, please run update-grub command only. Not update-grub2. (Although i have no idea what is the difference)