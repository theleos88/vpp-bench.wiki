Welcome to the vpp-bench wiki! This is a TODO list on how to perform experiments.

-------------


**1. Check NUMA nodes matching: CPU -> NUMA node <- Line card**
* To check CPU: ```lscpu | grep NUMA```
* To check LINE CARD: ```cat /sys/class/pci_bus/$PCI_PREFIX/device/numa_node```

Sample output:

```
lscpu | grep NUMA
 NUMA node(s):          2
 NUMA node0 CPU(s):     0-11,24-35
 NUMA node1 CPU(s):     12-23,36-47

cat /sys/class/pci_bus/0000:84/device/numa_nodes
 1
```

** 2. Set CPU in performance mode **
- *Warning:* This activates turbo boost. Remember to change

```
sudo cpupower frequency-set -g performance
```

** 3. deactivate turbo boost **

```
echo 1 | sudo tee  /sys/devices/system/cpu/intel_pstate/no_turbo
```







