[FD.io performance report (graphs - official baseline)](https://docs.fd.io/csit/rls1704/report/vpp_performance_tests/packet_throughput_graphs/l2.html)

[FD.io performance report (detailed - official baseline)](https://docs.fd.io/csit/rls1704/report/detailed_test_results/vpp_performance_results/vpp_performance_results_l2.html#ge2p1x520-eth-l2xcbase-ndrpdrdisc)

our architecture: 10ge2p1x520-eth-l2xcbase

# TODO List for the experiments

The full list can be found [here](https://wiki.fd.io/view/VPP/How_To_Optimize_Performance_(System_Tuning)).
The current list is actually sufficient for our experiments.

-------------


**1. Check NUMA nodes matching: CPU -> NUMA node <- Line card**
* To check CPU: ```lscpu | grep NUMA```
* To check LINE CARD: ```cat /sys/class/pci_bus/$PCI_PREFIX/device/numa_node```
* Graphical tool: ```lstopo```


Sample output:

```
lscpu | grep NUMA
 NUMA node(s):          2
 NUMA node0 CPU(s):     0-11,24-35
 NUMA node1 CPU(s):     12-23,36-47

cat /sys/class/pci_bus/0000:84/device/numa_nodes
 1
```

**2. Set CPU in performance mode**
- *Warning:* This activates turbo boost. Remember to change

```
sudo cpupower frequency-set -g performance
```

**3. Deactivate turbo boost**

```
echo 1 | sudo tee  /sys/devices/system/cpu/intel_pstate/no_turbo
```

**to check frequency:**
```
sudo cat /sys/devices/system/cpu/cpu${id}/cpufreq/cpuinfo_cur_freq
```




