In `/opt/openstack-ansible` directory cherry pick newton ansible designate playbook:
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
cd /opt/openstack-ansible
git add ansible-role-requirements.yml
git add  doc/source/developer-docs/advanced-role-docs.rst
git add etc/openstack_deploy/user_secrets.yml
git add playbooks/vars/configs/haproxy_config.yml
```
Output from cherry pick: https://github.com/eglute/newtondns/blob/master/starthere#L1
Once the conflicts are resolved, `git status` should show the following:
```
git status
On branch stable/newton
Your branch is up-to-date with 'origin/stable/newton'.
You are currently cherry-picking commit 835bec6c.
  (all conflicts fixed: run "git cherry-pick --continue")
  (use "git cherry-pick --abort" to cancel the cherry-pick operation)

Changes to be committed:

	modified:   ansible-role-requirements.yml
	modified:   doc/source/developer-docs/advanced-role-docs.rst
	new file:   etc/openstack_deploy/conf.d/designate.yml.aio
	new file:   etc/openstack_deploy/conf.d/designate.yml.example
	modified:   etc/openstack_deploy/user_secrets.yml
	modified:   playbooks/defaults/repo_packages/openstack_services.yml
	new file:   playbooks/inventory/env.d/designate.yml
	modified:   playbooks/inventory/group_vars/all.yml
	new file:   playbooks/inventory/group_vars/designate_all.yml
	new file:   playbooks/os-designate-install.yml
	modified:   playbooks/vars/configs/haproxy_config.yml
	new file:   releasenotes/notes/add-designate-to-repo-7be6ea74870196ff.yaml
	modified:   tests/test_inventory.py
```
Next, download [playbook-patch](https://github.com/eglute/newtondns/blob/master/playbook-patch) and apply patch in the openstack-ansible directory:
```
cd /opt/openstack-ansible
wget https://raw.githubusercontent.com/eglute/newtondns/master/playbook-patch
git apply playbook-patch 
git status
```

After the patch is applied, git status should show the following:
```
git status
On branch stable/newton
Your branch is up-to-date with 'origin/stable/newton'.
You are currently cherry-picking commit 835bec6c.
  (all conflicts fixed: run "git cherry-pick --continue")
  (use "git cherry-pick --abort" to cancel the cherry-pick operation)

Changes to be committed:

	modified:   ansible-role-requirements.yml
	modified:   doc/source/developer-docs/advanced-role-docs.rst
	new file:   etc/openstack_deploy/conf.d/designate.yml.aio
	new file:   etc/openstack_deploy/conf.d/designate.yml.example
	modified:   etc/openstack_deploy/user_secrets.yml
	modified:   playbooks/defaults/repo_packages/openstack_services.yml
	new file:   playbooks/inventory/env.d/designate.yml
	modified:   playbooks/inventory/group_vars/all.yml
	new file:   playbooks/inventory/group_vars/designate_all.yml
	new file:   playbooks/os-designate-install.yml
	modified:   playbooks/vars/configs/haproxy_config.yml
	new file:   releasenotes/notes/add-designate-to-repo-7be6ea74870196ff.yaml
	modified:   tests/test_inventory.py

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   playbooks/defaults/repo_packages/openstack_services.yml
	modified:   playbooks/inventory/env.d/designate.yml
	modified:   playbooks/inventory/group_vars/designate_all.yml
	modified:   playbooks/os-designate-install.yml
	modified:   playbooks/vars/configs/haproxy_config.yml

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	playbook-patch
```

Next: [Checkout designate role](https://github.com/eglute/newtondns/wiki/Checkout-designate-role)

Go back to all the steps: [Designate Neutron Integration with Bind9](https://github.com/eglute/newtondns/wiki/Designate-Neutron-Integration-with-Bind9)