# # Troubleshooting bind+designate integration

## # On the bind server:
Dump all the zones, output will be in `/var/cache/bind` directory
```
rndc dumpdb -all
```