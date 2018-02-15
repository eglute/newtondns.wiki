Add the following file `/etc/openstack_deploy/conf.d/designate.yml:

```
---
dnsaas_hosts:
  aio1:
    ip: 172.29.236.100
```

Alternatively, you can add something similar to this in `/etc/openstack_deploy/openstack_user_config.yml`, change node names and ips as appropriate:

```
dnsaas_hosts:
  cn523:
    ip: 172.26.144.1
  cn527:
    ip: 172.26.144.5
  cn532:
    ip: 172.26.144.10
```

