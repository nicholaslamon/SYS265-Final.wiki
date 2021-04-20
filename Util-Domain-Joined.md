Join Util1 to the domain was done with a few commands.

`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

This command was used in order to install the realm packages. These packages are used to join a Linux machine to a Windows domain. After installing those, the following command was run to join the domain itself:

`realm join --user=Administrator group1.local`

![image](https://user-images.githubusercontent.com/70775749/115474487-88e54980-a20b-11eb-8850-15e7c38dfcc7.png)

