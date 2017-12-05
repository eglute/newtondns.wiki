Cherry pick newton ansible designate playbook:
```
git cherry-pick 835bec6c3656151deaa8632c2772f638095eb7ae
```
Resolve the following files manually:
```
ansible-role-requirements.yml
doc/source/developer-docs/advanced-role-docs.rst
etc/openstack_deploy/user_secrets.yml
playbooks/vars/configs/haproxy_config.yml
```
Once resolved, do:
```
git add ansible-role-requirements.yml
git add  doc/source/developer-docs/advanced-role-docs.rst
git add etc/openstack_deploy/user_secrets.yml
git add playbooks/vars/configs/haproxy_config.yml
```
Output from cherry pick: https://github.com/eglute/newtondns/blob/master/starthere#L1
