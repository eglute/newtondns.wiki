On designate container:
```
apt-get install bind9 bind9utils bind9-doc
```
Copy over rndc key to `/etc/designate/` directory. Must be the same one as on the bind server.
How to create new rndc key: https://github.com/eglute/newtondns/wiki/Create-new-rndc-key

Go to /openstack/venvs/designate-r14.4.0/bin or similar and run the following:
```
./designate-manage pool update
```
Check pool file being used, make sure it has correct settings for the bind server:
```
./designate-manage pool generate_file --file /tmp/pools.yaml
```
If needed, update the pools.yaml file and re-run `./designate-manage pool update` command.
