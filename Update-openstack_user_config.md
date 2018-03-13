Update `/etc/openstack_deploy/openstack_user_config.yml` to include `dnsaas_hosts` IPs:

```
dnsaas_hosts:
  aio1:
    ip: 172.29.236.100
```

After running playbooks, this should create `/etc/openstack_deploy/conf.d/designate.yml` that looks similar to this with the above input:

```
---
dnsaas_hosts:
  aio1:
    ip: 172.29.236.100
```