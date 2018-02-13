
```
git clone https://github.com/openstack/openstack-ansible-os_designate /etc/ansible/roles/os_designate
cd /etc/ansible/roles/os_designate/
git checkout stable/ocata
```
Apply patch:
```
wget https://raw.githubusercontent.com/eglute/newtondns/master/role-patch
git apply role-patch
git status
```
After applying patch, git status should show the following differences:
```
git status
On branch stable/ocata
Your branch is up-to-date with 'origin/stable/ocata'.
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   defaults/main.yml
	modified:   handlers/main.yml
	modified:   tasks/designate_install.yml

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	role-patch

no changes added to commit (use "git add" and/or "git commit -a")
```

**You will need to update pool info with your own values.**


Next: [update secrets.](https://github.com/eglute/newtondns/blob/master/insert%20user_secrets.yml)