```
designate_pools_yaml:
-   attributes: {}
    description: Default BIND9 Pool
    name: default
    nameservers:
      - host: <ip of bind server>
        port: 53
    ns_records:
      - hostname: bind_dns_01.
        priority: 1
    targets:
      - description: BIND9 Server
        masters:
          - host: <ip of designate container 1>
            port: 5354
          - host: <ip of designate container 2>
            port: 5354
          - host: <ip of designate container 3>
            port: 5354
        options:
            host: <ip of bind server>
            port: 53
            rndc_host: <ip of bind server>
            rndc_key_file: /etc/bind/rndc1.key
            rndc_port: 953
        type: bind9
```
May need to re-run designate-manage pool command.

Go to `/openstack/venvs/designate-r14.4.0/bin` or similar and run the following:
```
./designate-manage pool update
```