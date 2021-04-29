# Remote yum install via Ansible
The process for this is straightforward. 

Simply create a [playbook yml](https://github.com/nicholaslamon/SYS265-Final/blob/4ddfa5fec51d0044bfb12dd4aea8cbf898f8574a/tree.yml) file like you would for any module except instead of using `roles` in the yml, you would use `yum`. And make sure to become root or the command will not be able to execute. This can be done by adding the line: `become: true`

For this example, tree was installed on `util1-group1`:

```
- hosts: tree
  become: true
  tasks: 
    - name: install tree
      yum:
         name: tree
```


Next update `inventory.txt` to add the new host.

```
[tree]
util1-group1
```
Then run the playbook command as you would for any other:

![Example](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/ansible%20command.png)

Then very install on the remote CentOs machine:

![Example](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/install.png)


# Remote apt install via Ansible
Update `inventory.txt.` to include a new host named: `apache`. Assign it to the machine `docker-group1`.
```
[apache]
docker-group1
```

Create a [playbook](https://github.com/nicholaslamon/SYS265-Final/blob/145c7e658d0319f37109993f694841ae573fd22b/apache.yml) that uses `apt` as shown below:
```
- hosts: apache
  become: true
  tasks:
    - name: Install apache httpd
      apt:
        name: apache2
```
Then run the playbook:
![](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/deploy_httpd.png)



# Linux Local User add via Ansible
**For user add, ssh into mgmt02 from a windows GUI. Copy/Paste is required here**

Update `inventory.txt` to add the new host: `l_user`
```
[l_user]
util1-group1
```

Assign it to `util1-group1`

In order for a password to be assigned via ansible, it has to be encrypted. 

You can do this with the command: `mkpasswd`

Installation:

`sudo apt-get install -y whois` 

Then run the command:

`mkpasswd --method=sha-512`

![example](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/hash%20value.png)

Enter `Project1` in the password field. The copy the generated hash value.

Create a [playbook](https://github.com/nicholaslamon/SYS265-Final/blob/9c40463b116a2c704dc9fad8aa5c662fb122029a/linuxuser.yml) named `linuxuser.yml` in /ansible/roles

Fill it like this:
![example](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/linuxuser_yml.png)

Pasting the hash value created earlier in the password field

Then run the playbook:

![run](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/palybook_luser_runPNG.PNG)

And verify:

![good to go](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/sucess_luser.png)

# Domain User add via Ansible
**Before beginning, ad01 must have sshd running and fully working**

Add windows host and variables to `inventory.txt`:

![Example](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/windows_in_inventory.png)

Create domain.yml file like this:

![Text](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/domain_playbook.png)

Running the [playbook](https://github.com/nicholaslamon/SYS265-Final/blob/1649099be6a1b754a7fb23ac68dfc0884f3eaae5/domain.yml) works a little bit differently. You have to make sure it's executed as the domain admin:

![](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/NickLamon.png)

Now verify:

![Example](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/nick_in_ad.png)
