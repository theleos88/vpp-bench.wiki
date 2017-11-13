## Downloading & Installing
The following steps explain how to clone and to compile VPP-1704:

```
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
To run vpp:
```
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



# VAT: vpp_api_test
```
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

[VAT  ref](https://wiki.fd.io/view/VPP/How_To_Use_The_API_Trace_Tools)
