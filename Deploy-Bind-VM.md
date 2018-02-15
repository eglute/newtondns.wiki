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
vi named.conf.options
