# Util1 Domain Join
Join Util1 to the domain was done with a few commands.

`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

This command was used in order to install the realm packages. These packages are used to join a Linux machine to a Windows domain. After installing those, the following command was run to join the domain itself:

`realm join --user=Administrator group1.local`

![image](https://user-images.githubusercontent.com/70775749/115474487-88e54980-a20b-11eb-8850-15e7c38dfcc7.png)

# Docker netplan
[00-instaler-config.yaml](https://github.com/nicholaslamon/SYS265-Final/blob/862c861bea1138db43150938e8c3be9d55fc152d/99-instaler-config.yaml)
```
network:
  version: 2
  ethernets:
     ens160:
       dhcp4: no
       addresses:
        - 172.16.1.16/24
       gateway4: 172.16.1.2
       nameservers:
         search: [group1.local]
         addresses: [172.16.1.12, 172.16.1.13]
```
# Have MGMT02 configured and ready to go!
The Netplan file should look similar to [this](https://github.com/nicholaslamon/SYS265-Final/blob/8f1db6a2d56f14d046be91e2b0259972ffb49956/00-installer-config.yaml):
```
network:
  version: 2
  ethernets:
     ens160:
       dhcp4: no
       addresses:
        - 172.16.1.16/24
       gateway4: 172.16.1.2
       nameservers:
         search: [group1.local]
         addresses: [172.16.1.12, 172.16.1.13]
```
## Prep work:
### Install ansible on MGMT02
`sudo apt install ansible sshpass python3-paramiko`

### Install ansible on Util
`sudo apt install ansible sshpass python3-paramiko`

### Deployer User Account
1. add a user account named `deployer` on both MGMT02 and Util that has the same password
2. `deployer` should be sudo
3. Next add the following [file](https://github.com/nicholaslamon/SYS265-Final/blob/92b821a4451cb0701c31569fa2fa2f9e7269351d/group1) to /etc/sudoers.d/group1 (on both machines):
![Example](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/group1.png)

### Creating the RSA Keypair
ON MGTM02:

Navigate to /home/deployer/.ssh/ or create it and make sure you own it!

Then run this command as USER! **Do NOT run it as root or sudo**

`ssh-keygen -t rsa -C "deployer"`

Press enter for the first and second prompt 

Next copy the public key to util:

`ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@util1-group1`

You should be good to go for passwordless login!


## Using Ansible
Create the ansible directory

`mkdir -p ansible/roles`

`cd /home/delopyer/ansible/`


Create the inventory.txt file and add util to it:

`touch inventory.txt`

`echo util1-group1 >> inventory.txt`

Test connectivity:

`ansible all -m ping -i inventory.txt`

*Note: This should print green. If it doesn't try rerunning it. 

### Deploying scripts! 
Now you're ready to start deploying scripts across your ansible network. You can find those here, https://galaxy.ansible.com/

This is a pretty straightforward task. First you download a module with ansible-galaxy. Then create the yml file. Then finish it by tagging hosts in inventory.txt and running the script with ansible-playbook.

For this project, nignx was deployed on util1-group1

`cd /home/user/ansible`

`ansible-galaxy install suzuki-shunsuke.nginx_centos -p roles/`

`sudo nano roles/nginx.yml`

Now create the [yml](https://github.com/nicholaslamon/SYS265-Final/blob/5f5a58492ecd261701e4ca214109bf247ad3eea7/nginx.yml) file:

![playbook](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/nginx_playbook.png)


Navigate back to /home/deployer/ansible and edit the inventory to add `[nginx]` above util1-group1

Then run the playbook!

![playbook](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/playbook.png)

### Verifying Nginx install
Go back to util1-group1 and check the nginx version

![version](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/nginx.png)
