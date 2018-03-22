# Cisco UCS Cpu Layout 

* Cpu information can be found in `/proc/cpuinfo`

* An easier way to check the cpu layout:

  * `RTE_SDK="/path/to/dpdk/"`

  * Run the python script `$RTE_SDK/usertools/cpu_layout.py` which displays a similar output as below.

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

* Our UCS server has two dual port intel x520 network adapters.

* 4 pci interfaces that can be bound to dpdk. 

* It is important to have an idea about the NUMA nodes and pci interface connection before launching VPP.

* In our architecture, 2 pci interfaces are connected to Socket 0 of cpu and 2 pci interfaces are connected to Socket 1.

|Pci Address |NUMA Node|
|------------|---------|
|0000:0b:00.0|    0    |
|0000:0b:00.1|    0    |
|0000:84:00.0|    1    |
|0000:84:00.1|    1    |

# System Tuning

## Isolation of cpu cores

* Cpu cores can be isolated completely from any threads (kernel threads also) being scheduled on the specified cores.

* Cpu cores can be isolated by adding isolcpus to `GRUB_CMDLINE_LINUX_DEFAULT` in the default grub file (/etc/default/grub) and specifying the lcores id of all the lcores we would like to isolate.

  * Example : `GRUB_CMDLINE_LINUX_DEFAULT="quiet splash isolcpus=9,10,21,22,33,34,45,46 hugepagesz=1GB hugepages=64 default_hugepagesz=1GB"`
  * In this example four physical cores two from each NUMA Node ( core 11 and core 12) with lcores 9,10,21,22,33,34,45,46 are isolated. 

## Hugepages

* It is suggested to set hugepages size to 1G which will drastically reduce the initialization times for dpdk applications.

* Hugepages default size can be changed by adding `default_hugepagesz` in the grub file.
  * Example : `GRUB_CMDLINE_LINUX_DEFAULT="quiet splash isolcpus=9,10,21,22,33,34,45,46 hugepagesz=1GB hugepages=64 default_hugepagesz=1GB"`
  * In this example, the hugepage size is set to 1G and 60 hugepages are initialized after booting the system.
* Cleaning up hugepapges `bash:$sudo rm /dev/hugepages/*`
* Number of hugepages can be updated in runtime with the command below \
`echo X | sudo tee /sys/kernel/mm/hugepages/hugepages-1048576kB/nr_hugepages` \
where X=number of hugepages \
`Note: The directory "hugepages-1048576kB" depends on the default hugepages size`

## Grub Update

Two steps for the above changes to take effect
```
bash:$update-grub
bash:$sudo reboot
```

Warning: Be careful with update-grub command. If grub is not successfully updated on the boot partition, there can be a grub rescue error while rebooting. Check the boot partition where the grub file needs to be updated.


## Set Cpu in performance mode
```
bash:$ sudo cpupower frequency-set -g performance
```

Warning: This activates turbo boost. Remember to change

## Deactivate turbo boost
```
bash:$ echo 1 | sudo tee  /sys/devices/system/cpu/intel_pstate/no_turbo
```

## VPP configuration

* The best performance is achieved under the following cases:
  * running vpp on lcores which are isolated
  * lcores should be selected in a way that they are on the same NUMA node as that of the network interfaces.
  * This makes the i/o faster and less number of clock cycles are spent in i/o compared to the case where cpu cores on which vpp runs and network interfaces are on different NUMA nodes.

Sample vpp configuration for cpu and dpdk interfaces : 
```
cpu { main-core 21 corelist-workers 22 } 
dpdk { dev 0000:84:00.0 {num-rx-queues 2 num-rx-desc 2048 } dev 0000:84:00.0 {num-rx-queues 2 num-rx-desc 2048 } socket-mem 8192,8192 }
```
**WARNING**: when using the workers, DO NOT use the pthreads, because it does not work.


### Socket-Mem
* While making sure that the lcores on which vpp is launched and the network interfaces are on the same numa node, it also important to initialize enough memory on the same numa node.
* In the above sample configuration, main-core, worker core, 2 dpdk interfaces are all on numa node 1. So it is important to specify enough memory on numa 1 in the "socket-mem" parameter.


