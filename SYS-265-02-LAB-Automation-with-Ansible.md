ansible01 IP: 10.0.5.91/24
ansible02 IP: 10.0.5.92/24
controller1 IP: 10.0.5.90/24
use nmtui for the network configuration
create sudo user for you (Maxwell) and deployer
on mgmt01 add DNS A and PTR records

Install ansible on your controller
sudo apt-add-repository ppa:ansible/ansible
sudo apt-get update
sudo apt-get install sshpass ansible -y
sudo apt-get install python-pip python-setuptools -y
sudo pip install wheel pywinrm pywinrm[kerberos]

create a sudoers file for all 3 systems
vi /etc/sudoers.d/sys265
put this command in that file
deployer         ALL=(ALL)        NOPASSWD: ALL

Create a key
On controller create an RSA keypair with a passphrase
ssh-keygen -t rsa
Add deployer@controller's public key to deployer accounts on ansible 1 and 2
ssh-copy-id deployer@ansible01-amber
ssh-copy-id deployer@ansible02-amber
The following commands allows you to use your passphrase once every 4 hours.
eval $(ssh-agent)
ssh-add -t 14400

create a .txt file in controller
mkdir -p ansible/roles
cd ansible
vi inventory.txt
put inside
ansible1-maxwell
ansible2-maxwell

create a playbook
ansible-galaxy install semuadmin.webmin -p roles/
vi roles/webmin.yml
put into webmin.yml
---
  - name: webmin SYS265
    hosts: webmin
    become: true
    vars:
            install_utilities: true
            firewalld_enable: true
    roles:
            - semuadmin.webmin

Cockpit Download
ansible-galaxy install oasis_roles.cockpit
ansible-galaxy install oasis_roles.firewalld
create a .yml file
vi roles/cockpit.yml
script for file
- hosts: cockpit
  become: true
  roles:
          - oasis_roles.cockpit
          - oasis_roles.firewalld

  vars:
          firewalld_zone: public
          firewalld_ports_open:
                  - proto: tcp
                    port: 9090
edit the inventory.txt file
vi inventory.txt
Should look like
[cockpit]
ansible1-maxwell
[webmin]
ansible2-maxwell
next run the command
ansible-playbook -i inventory.txt roles/cockpit


