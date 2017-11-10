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



```
if it doesn't show anything then VPP is not working

## Cross-connect


# VAT: vpp_api_test