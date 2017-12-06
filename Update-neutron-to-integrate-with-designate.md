Add to /etc/ansible/roles/os_neutron/templates/neutron.conf.j2:
Under default add:
```
dns_domain = example.net.
external_dns_driver = designate
```
Add new section:
```
[designate]
url = http://<api_ip>:9001/v2
admin_auth_url = http://<api_ip>:35357/v3
admin_username = designate
admin_password = "{{ designate_service_password }}"
admin_tenant_name = service
admin_project_name = service
allow_reverse_dns_lookup = True
ipv4_ptr_zone_prefix_size = 24
ipv6_ptr_zone_prefix_size = 116
insecure = True
cafile = "{{ haproxy_user_ssl_cert }}"
```

Add **dns** to **ML2** extension to /etc/ansible/roles/os_neutron/templates/plugins/ml2/ml2_conf.ini.j2:
```
extension_drivers = port_security{% if 'qos' in neutron_plugin_base %},qos{% endif %},dns
```
More info here: https://docs.openstack.org/newton/networking-guide/config-dns-int.html