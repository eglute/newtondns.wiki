The following steps are executed the following steps on a utility container in AIO, you may skip downloading the image if you already have the Ubuntu image and flavor creation if you have appropriate flavor.

```
lxc-attach -n aio1_utility_container-*
wget wget http://cloud-images.ubuntu.com/xenial/current/xenial-server-cloudimg-amd64-disk1.img
source openrc
openstack image create --container-format bare --file xenial-server-cloudimg-amd64-disk1.img ubuntu-xenial
openstack flavor create --ram 2048 --disk 0 --ephemeral 0 --vcpus 4 --public ubuntu1604
```

Create new VM, attach it to private network.

```
nova boot --image ubuntu-xenial --flavor ubuntu1604 --nic net-id=56813a5a-c330-46c3-aa71-cb949f2ca733 --key-name dnskey bind1
```

Assign it a floating IP. Bind server will need to talk to the designate containers directly.

Create or update security groups to allow ssh, TCP, UDP to the Bind server. 

Ports opened should be as follows:
[todo: insert ports]


Connect to the bind server:
```
ssh -i dnskey.pem ubuntu@172.29.249.114
```

On a bind server:
```
apt-get update
apt-get install bind9 bind9utils bind9-doc
cd /etc/bind
rndc-confgen -a -k designate-sha -c rndc1.key -r /dev/urandom -A hmac-sha512
chmod 640 rndc1.key
vi named.conf
```

Sample named.conf:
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
Update `named.conf.options` file.
```
vi named.conf.options
```

Sample `named.conf.options`:
```
acl "trusted" {
        localhost;    # ns1 - can be set to localhost
        172.29.248.0/22;  # public subnet
        192.168.74.0/28;
        10.255.255.105;
        172.29.236.203;
        172.29.248.100;
        172.29.238.211;
        172.29.236.100;
        10.182.1.116;
        172.29.237.130;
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
        // If there is a firewall between you and nameservers you want
        // to talk to, you may need to fix the firewall to allow multiple
        // ports to talk.  See http://www.kb.cert.org/vuls/id/800113

        // If your ISP provided one or more IP addresses for stable
        // nameservers, you probably want to use them as forwarders.
        // Uncomment the following block, and insert the addresses replacing
        // the all-0's placeholder.

        // forwarders {
        //      0.0.0.0;
        // };

        //========================================================================
        // If BIND logs error messages about the root key being expired,
        // you will need to update your keys.  See https://www.isc.org/bind-keys
        //========================================================================
        dnssec-validation auto;

        auth-nxdomain no;    # conform to RFC1035
};
```

Check for errors by running ` named-checkconf named.conf.options `.
Restart bind `service bind9 restart`.
Check things: `dig @192.168.74.7 google.com`. 
By default, logs for bind9 can be found in `/var/log/syslog`.




