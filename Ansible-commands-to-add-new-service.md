```
cd /opt/openstack-ansible
openstack-ansible playbooks/lxc-containers-create.yml --limit designate_all
ansible -m setup all
openstack-ansible playbooks/repo-build.yml 
openstack-ansible playbooks/os-haproxy
openstack-ansible playbooks/os-designate-install.yml 
```