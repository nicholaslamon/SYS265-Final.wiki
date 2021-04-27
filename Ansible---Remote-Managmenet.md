# Remote yum install via Ansible
The process for this is straightforward. 

Simply create a playbook yml file like you would for any module except instead of using `roles` in the yml, you would use `yum`

For this example, tree was installed on `util1-group1`:

![Example](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/tree.png)

Next update `inventory.txt` to add the new host.

Then run the playbook command as you would for any other:

![Example](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/ansible%20command.png)

Then very install on the remote CentOs machine:

![Example](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/install.png)


# Remote apt install via Ansible

# Linux Local User add via Ansible
Update `inventory.txt` to add the new host: `l_user'

Assign it to `util1-group1`

Create a playbook named `linuxuser.yml` in /ansible/roles

Fill it like this:


# Domain User add via Ansible
