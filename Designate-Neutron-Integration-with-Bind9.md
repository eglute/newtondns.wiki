Install Newton Designate on OSA
1. [Cherry pick newton Designate playbooks in /opt/openstack-ansible. Resolve cherry pick conflicts](https://github.com/eglute/newtondns/wiki/Cherry-pick-ansible-playbook)
2. [Checkout designate role in /etc/ansible](https://github.com/eglute/newtondns/wiki/Checkout-designate-role)
3. Configure user secrets, insert the following entries (with your own very secret secrets) into [user_secrets.yml](https://github.com/eglute/newtondns/blob/master/insert%20user_secrets.yml) 
5. (if not ready yet) deploy bind server on separate VM
6. Configure Designate Pools (will need bind server info)
7. Run ansible bits
8. [Verify bind + designate connectivity](https://github.com/eglute/newtondns/wiki/Troubleshooting-bind-designate-integration)
9. Configure Neutron to use Designate
10. Run Neutron playbooks
11. Test Neutron with Designate
