# Troubleshooting bind+designate integration

## On the bind server:
### Bind Cache
Dump all the zones, output will be in `/var/cache/bind` directory:
```
rndc dumpdb -all
```
If bind+designate integration is working correctly, zones similar to `slave.example.com.471bc83a-d58f-4270-ac69-8f747b6760c81` should show up in `/var/cache/bind` directory after they have been created through designate.

If there are issues with stale entries or otherwise messed up bind entries, try flushing the cache:
```
rndc flush
```
More info: https://deepthought.isc.org/article/AA-01002/0/How-do-I-flush-or-delete-incorrect-records-from-my-recursive-server-cache.html

### Bind Logs
Logs for Bind server by default are in /var/log/syslog, unless configured differently. If there are issues with bind server configuration or bind ACLs, they may be revealed in the logs.

### Bind Config
named.conf and named.conf.options examples here: https://github.com/eglute/newtondns/wiki/Setting-up-bind9-server-to-work-with-Designate

### Useful links
Zone transfer: http://www.zytrax.com/books/dns/ch7/xfer.html#request-ixfr
Bind Refused from non-master: http://gregsowell.com/?p=172
Bind disable ipv6: https://gir.me.uk/posts/disabling-bind9-ipv6-on-debian-8-0-ubuntu-lts-16-04.html

## On the designate container:
### Verify Designate+Bind connectivity: 
Where designate is running, make sure rndc can communicate to the bind server. Both designate and bind servers should have the same rndc key setup. The key must have proper permissions, so execute `chmod 640 key`. 
Test RNDC communications from where designate is running:
```
rndc -s 172.29.249.114 -p 953 -k /etc/designate/rndc.key status
version: BIND 9.10.3-P4-Ubuntu <id:ebd72b3>
boot time: Thu, 16 Nov 2017 20:33:19 GMT
last configured: Fri, 17 Nov 2017 18:49:30 GMT
CPUs found: 4
worker threads: 4
UDP listeners per interface: 2
number of zones: 11
debug level: 0
xfers running: 0
xfers deferred: 0
soa queries in progress: 0
query logging is OFF
recursive clients: 0/0/1000
tcp clients: 0/100
server is up and running
root@aio1-designate-container-d2932da7:/etc/designate# 
```
Where 172.29.249.114 is our bind server.

### Adding zones manually
If designate is issuing rndc commands but nothing appears to be happening, try running rndc addzone command manually from the designate server. There probably will be a command to copy from designate logs, try running that. The format should be similar to:
```
rndc -s <bind ip> -p 953 -k /etc/bind/rndc1.key addzone example.net  '{ type slave; masters { <designate container ip> port 5354;}; file "slave.example.net.f46fc57e-c46b-4af2-a526-ba2b58b6e1e0"; };'
```

### Deleting zombie zones
If there appears a zone that keeps trying to transfer to bind server, but nothing in designate, from designate container delete the zone:
```
rndc -s <bind ip> -p 953 -k /etc/bind/rndc.key delzone -clean example.com
```
where the format for the command above is as follows:
```
rndc -s <bind ip> -p 953 -k <rndc key> delzone -clean <zone to delete>
```
### [Drop Designate database](https://xkcd.com/327/) 
If things go terribly wrong, and nothing appears to work, do the following:
1. Drop Designate database. To do, connect to utility container, use mysql CLI to do the dropping.
2. Re-run Designate playbook.
3. Go to `/openstack/venvs/designate-r14.4.0/bin` or similar and run the following:
```
./designate-manage database sync
./designate-manage pool update
```
If in doubt, check what pools.yaml file is being used by running the following:
```
./designate-manage pool generate_file --file /tmp/pools.yaml
```
The pools.yaml file should be similar to: https://github.com/eglute/newtondns/wiki/Sample-pools.yaml

### Restart All Designate Services:
```
systemctl restart designate-sink; 
systemctl restart designate-worker; 
systemctl restart designate-central; 
systemctl restart designate-producer; 
systemctl restart designate-api; 
systemctl restart designate-mdns;
```
