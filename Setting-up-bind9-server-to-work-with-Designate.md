On Ubuntu:
```
apt-get install bind9 bind9utils bind9-doc
```
Sample `named.conf` in `/etc/bind/`
```
include "/etc/bind/rndc1.key";
controls { 
        inet 127.0.0.1 port 953 allow { localhost; } keys { "designate-sha"; }; 
        inet 192.168.74.7 port 953  allow { any; } keys { "designate-sha"; }; 
        inet 192.168.74.7 port 953  allow { 172.29.237.130; } keys { "designate-sha"; }; 
};

include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
include "/etc/bind/named.conf.default-zones";
```

Sample named.conf.options. For prod I would suggest changing `any` to actual IPs or ACLs.
```
acl "trusted" {
        localhost;    # ns1 - can be set to localhost
        172.29.248.0/22;  # public subnet
        172.29.237.130; # designate container
};
options {
	directory "/var/cache/bind";
	allow-new-zones yes; 
        request-ixfr no;
        allow-query { trusted; }; 
	allow-notify { 172.29.248.100; 172.29.237.130; };
        allow-update { any; }; 
	recursion no;
	listen-on { any; };
        dnssec-validation auto;
	auth-nxdomain no;    # conform to RFC1035
}
```
**For prod I would suggest changing `any` to actual IPs or ACLs.**

By default, logs go to `/var/log/syslog`.
Slave zones will be created in `/var/cache/bind` when Designate adds a zone.

### Useful links
Zone transfer: http://www.zytrax.com/books/dns/ch7/xfer.html#request-ixfr
Bind Refused from non-master: http://gregsowell.com/?p=172
Bind disable ipv6: https://gir.me.uk/posts/disabling-bind9-ipv6-on-debian-8-0-ubuntu-lts-16-04.html