Some of these might take a while. Some may need to be run twice. 
```
cd /opt/openstack-ansible
ansible -m setup all
openstack-ansible playbooks/lxc-containers-create.yml --limit designate_all
ansible -m setup all
openstack-ansible playbooks/repo-build.yml 
openstack-ansible playbooks/haproxy-install.yml
openstack-ansible playbooks/os-designate-install.yml 
```