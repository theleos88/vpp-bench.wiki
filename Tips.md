

## Watch

VPP1704:
```
watch "sudo $SFLAG $BINS/vppctl -p `vppprefix` show run && sudo $SFLAG $BINS/vppctl -p `vppprefix` clear run"

watch -n 10 "sudo $SFLAG $BINS/vppctl -p `vppprefix` show int && sudo $SFLAG $BINS/vppctl -p `vppprefix` clear interfaces"

#show Hardware and clean counter every 10 secs
watch -n 10 "sudo $SFLAG $BINS/vppctl -p `vppprefix` show hardware && sudo $SFLAG $BINS/vppctl -p `vppprefix` clear hardware-interfaces"
```

VPP1710
```
watch -n 10 "sudo -E $BINS/vppctl -s /tmp/cli.sock show int && sudo -E $BINS/vppctl -s /tmp/cli.sock clear interfaces"
```

```
watch -d  "sudo -E $BINS/vppctl -s /tmp/cli.sock show hardware"
```

http://www.linfo.org/watch.html