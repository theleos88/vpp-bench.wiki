[Detailed list of options for startup-conf file](https://wiki.fd.io/view/VPP/Command-line_Arguments)

## Downloading & Installing
The following steps explain how to clone and to compile VPP-1704:

```bash
#original code
git clone https://gerrit.fd.io/r/vpp
cd vpp

#to switch in the stable version used in TPT
git checkout origin/stable/1704

#to check what is the version you are using
git branch

#to compile
make bootstrap
make build-release
```

### issues

`make wipedist`

`make distclean`

`make wipe-release`



# First Experiment
It is important to setup the system modifying following variables based on configuration of your system! (`config.sh`)

```
# Config
export CONFIG_DIR=$HOME/vpp-bench/scripts

# VPP
export VPP_ROOT=vpp1704/vpp


# Packet generation module

### DPDK
export RTE_SDK=/usr/local/src/dpdk-17.02
export RTE_PKTGEN=/usr/local/src/pktgen-dpdk-pktgen-3.1.2
export RTE_TARGET=x86_64-native-linuxapp-gcc

### MOONGEN
export MOONGEN_PATH=/usr/local/src/MoonGen/
```
at the end export these variables in the system with `source config.sh`

Then, you should take a look to VPP startup: In the startup.conf is stored information used by VPP to configure the framework, take a look to [their documentation: detailed list of options for startup-conf file](https://wiki.fd.io/view/VPP/Command-line_Arguments)

NOW, we are able to run vpp:
```bash
cd $CONFIG_DIR
source config.sh
sudo killall vpp_main
./vpp_start-default.sh vpp123
```
Now you can enter in the VPP-CLI and try if it is working:
```
sudo $SFLAG $BINS/vppctl -p vpp123
    _______    _        _   _____  ___ 
 __/ __/ _ \  (_)__    | | / / _ \/ _ \
 _/ _// // / / / _ \   | |/ / ___/ ___/
 /_/ /____(_)_/\___/   |___/_/  /_/   

vpp123# 
vpp123# show int
              Name               Idx       State          Counter          Count     
TenGigabitEthernet84/0/0          1        down      
TenGigabitEthernet84/0/1          2        down      
local0                            0        down      

vpp123# show ?
```
if it doesn't show anything then VPP is not working

## Cross-connect
**Summary/usage**

`set interface l2 xconnect <interface> <peer interface>.`

**Description** 

Use this command put an interface into Layer 2 cross-connect mode. Both interfaces must be in this mode for bi-directioal traffic. All packets received on one interface will be transmitted to the other. 

```
sudo $SFLAG $BINS/vppctl -p vpp123
    _______    _        _   _____  ___ 
 __/ __/ _ \  (_)__    | | / / _ \/ _ \
 _/ _// // / / / _ \   | |/ / ___/ ___/
 /_/ /____(_)_/\___/   |___/_/  /_/   

vpp123# 
vpp123# set int l2 xconnect TenGigabitEthernetb/0/1 TenGigabitEthernetb/0/0

vpp123# set int state TenGigabitEthernetb/0/1 up

vpp123# set int state TenGigabitEthernetb/0/0 up

vpp123# show int
              Name               Idx       State          Counter          Count     
TenGigabitEthernet84/0/0          1        up      
TenGigabitEthernet84/0/1          2        up      
local0                            0        down      

```
**Test**
Let's start DPDK
```
./dpdk_start-pktgen.sh 

***************************
Using pkt_gen: /usr/local/src/pktgen-dpdk-pktgen-3.1.2
Pktgen-script: /home/valerio/vpp-bench/scripts/lua_forwarding-rate.lua
***************************
STARTING PKTGEN WITH DEFAULT PARAMETERS
```

Let's start/stop send traffic from port 1
```
Link State        :       <UP-10000-FD>       <UP-10000-FD>     ----TotalRate----
Pkts/s Max/Rx     :          12083004/0                 0/0            12083004/0
       Max/Tx     :                 0/0          14880774/0            14880774/0
MBits/s Rx/Tx     :                 0/0                 0/0                   0/0
Broadcast         :                   0                   0
Multicast         :                   0                   0
  64 Bytes        :            62871655                   0
  65-127          :                   0                   0
  128-255         :                   0                   0
  256-511         :                   0                   0
  512-1023        :                   0                   0
  1024-1518       :                   0                   0
Runts/Jumbos      :                 0/0                 0/0
Errors Rx/Tx      :                 0/0                 0/0
Total Rx Pkts     :            62871655                   0
      Tx Pkts     :                   0            77429248
      Rx MBs      :               42249                   0
      Tx MBs      :                   0               52032
ARP/ICMP Pkts     :                 0/0                 0/0
Tx Count/% Rate   :      Forever / 100%      Forever / 100%
Pattern Type      :             abcd...             abcd...
Tx Count/% Rate   :      Forever / 100%      Forever / 100%
PktSize/Tx Burst  :           64 /   32           64 /   32
Src/Dest Port     :         1234 / 5678         1234 / 5678
Pkt Type:VLAN ID  :     IPv4 / TCP:0001     IPv4 / TCP:0001
Dst  IP Address   :         192.168.1.1         192.168.0.1
Src  IP Address   :      192.168.0.1/24      192.168.1.1/24
Dst MAC Address   :   90:e2:ba:cb:f5:45   90:e2:ba:cb:f5:44
Src MAC Address   :   90:e2:ba:cb:f5:44   90:e2:ba:cb:f5:45
VendID/PCI Addr   :   8086:10fb/84:00.0   8086:10fb/84:00.1 -------------------
Pktgen> start 1
Pktgen> stop 1
```

### issues
```bash
#pkt-gen error
echo 60 | sudo tee /sys/kernel/mm/hugepages/hugepages-1048576kB/nr_hugepages
sudo rm /dev/hugepages/*
```


# VAT: vpp_api_test
```bash
export VPP_PLUGIN_PATH=$VPP_ROOT/build-root/install-vpp-native/vpp/lib64/vpp_api_test_plugins
sudo $SFLAG $BINS/vpp_api_test chroot prefix vpp123 plugin_path $VPP_PLUGIN_PATH
vat#
vat# help
```
To interact with vpp-cli. The API test tool exec command sends debug CLI commands to the data-plane, and prints the results:
```
vat# exec show int
              Name               Idx       State          Counter          Count     
TenGigabitEthernet84/0/0          1        down      
TenGigabitEthernet84/0/1          2        down      
local0                            0        down      
```
To interact with vpp-api (vat purpose)
```
vat# dump_interface_table
Interface                sw_if_index    
TenGigabitEthernet84/0/0 1              
TenGigabitEthernet84/0/1 2              
local0   
```

[VAT - official page](https://wiki.fd.io/view/VPP/How_To_Use_The_API_Trace_Tools)




------------

# Vpp 18.10

Little bug, in our environment:

```
diff --git a/src/plugins/dpdk/device/init.c b/src/plugins/dpdk/device/init.c
index ac20edc..07cb994 100755
--- a/src/plugins/dpdk/device/init.c
+++ b/src/plugins/dpdk/device/init.c
@@ -112,7 +112,7 @@ dpdk_flag_change (vnet_main_t * vnm, vnet_hw_interface_t * hi, u32 flags)
   else if (ETHERNET_INTERFACE_FLAG_CONFIG_MTU (flags))
     {
       xd->port_conf.rxmode.max_rx_pkt_len = hi->max_packet_bytes;
-      dpdk_device_setup (xd);
+      //dpdk_device_setup (xd);
     }
   return old;
 }
```
