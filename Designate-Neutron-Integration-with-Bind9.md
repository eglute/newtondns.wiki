Install Newton Designate on OSA
1. [Cherry pick newton Designate playbooks in /opt/openstack-ansible. Resolve cherry pick conflicts](https://github.com/eglute/newtondns/wiki/Cherry-pick-ansible-playbook)
2. [Checkout designate role in /etc/ansible](https://github.com/eglute/newtondns/wiki/Checkout-designate-role)
3. Configure user secrets, insert the following entries (with your own very secret secrets) into [user_secrets.yml](https://github.com/eglute/newtondns/wiki/Update-user-secrets) 
4. (if not ready yet) [deploy bind server on separate VM](https://github.com/eglute/newtondns/wiki/Deploy-Bind-VM)
5. Update [openstack_user_config](https://github.com/eglute/newtondns/wiki/Update-openstack_user_config).
6. [Run ansible bits](https://github.com/eglute/newtondns/wiki/Ansible-commands-to-add-new-service)
7. Configure [Designate Pools](https://github.com/eglute/newtondns/wiki/Sample-pools.yaml) (will need bind server info) in file `/etc/ansible/roles/os_designate/defaults/main.yml` under `designate_pools_yaml` section.
8. Re-run designate playbook.
9. [Finish configuring designate](https://github.com/eglute/newtondns/wiki/Finish-configuring-designate) 
10. [Verify bind + designate connectivity](https://github.com/eglute/newtondns/wiki/Troubleshooting-bind-designate-integration#on-the-designate-container)
11. [Configure Neutron to use Designate](https://github.com/eglute/newtondns/wiki/Update-neutron-to-integrate-with-designate)
12. Run Neutron playbooks (openstack-ansible os-neutron-install.yml )
13. [Test Neutron with Designate](https://docs.openstack.org/newton/networking-guide/config-dns-int.html#use-case-3-floating-ips-are-published-in-the-external-dns-service)
14. Deploy designator on bind server: https://github.com/eglute/designator

Bonus: Video on how it all works: Video on neutron+designate integration: https://www.openstack.org/videos/austin-2016/integration-of-neutron-nova-and-designate-how-to-use-it-and-how-to-configure-it
