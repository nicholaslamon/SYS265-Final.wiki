# Welcome to the SYS265-Final wiki!
### Brought to you by Nicholas Lamon, Blaise Notter, Nicholas Rubera, and Faisal Alghamdi.
***

This is the final for our SysAdmin & Net Services II class. We were assigned an unconfigured "medium" sized enterprise network (13 machines) and were tasked with setting up the following:

*Requirements hyperlink to documentation. Tests link to the videos
| Requirement | Description | Test|
| ------------- | ------------- | ------------- |
| [1.](https://github.com/nicholaslamon/SYS265-Final/wiki/AD-Infrastructure#setting-up-redundant-ad-ds)  | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1. | [WS1 + WS2 + MGMT1](https://youtu.be/Hft5wIhNAv4?t=2), [Manage AD](https://youtu.be/Hft5wIhNAv4?t=91) |
|[2.](https://github.com/nicholaslamon/SYS265-Final/wiki/Redudant-DHCP) | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.| [Test on WKS01](https://www.youtube.com/watch?v=dLXUkiRyRGI) |
|[3.](https://github.com/nicholaslamon/SYS265-Final/wiki/MGMT02-(Ansible-Controller)) | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems.| [MGMT2](https://youtu.be/dLXUkiRyRGI?t=71) |
| [4.](https://github.com/nicholaslamon/SYS265-Final/wiki/MGMT02-(Ansible-Controller)#util) | Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util using an Ansible playbook.| [Util Config](https://youtu.be/dLXUkiRyRGI?t=105), [Ansible Deployment](https://youtu.be/dLXUkiRyRGI?t=132) |
| [5.](https://github.com/nicholaslamon/SYS265-Final/wiki/AD-Infrastructure)  |MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems.| [Structure](https://www.youtube.com/watch?v=5D9PIf8BrQc) |
| [6.](https://github.com/nicholaslamon/SYS265-Final/wiki/Linux-Admin-Security-Group) | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).| [Linux Admin Test](https://www.youtube.com/watch?v=P6a-uf_6YxA) |
| [7.](https://github.com/nicholaslamon/SYS265-Final/wiki/Gitea-with-Docker) | Install docker and a wiki/application of your choice on docker. | [Gitea Test](https://youtu.be/P6a-uf_6YxA?t=188) |
| [8.](https://github.com/nicholaslamon/SYS265-Final/wiki/Group-Policies#workstation-rdp) | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another | [RDP](https://youtu.be/JrtTLTr7xHk) |
| [9.](https://github.com/nicholaslamon/SYS265-Final/wiki/Group-Policies#gpo-wallpaper) | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. | [Leahy Wallpaper](https://youtu.be/sqlmVxxB8rY) |
| [10.](https://github.com/nicholaslamon/SYS265-Final/wiki/Group-Policies#profiles-on-dfs) | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. | [Share Profiles](https://youtu.be/OBchKubkKDs) |
| [11.](https://github.com/nicholaslamon/SYS265-Final/wiki/Ansible---Remote-Managmenet#remote-apt-install-via-ansible) | Use Ansible to install an apt-package.| [mkpasswd](https://youtu.be/dKMHPnL3kvM) |
| [12.](https://github.com/nicholaslamon/SYS265-Final/wiki/Ansible---Remote-Managmenet#remote-yum-install-via-ansible) | Use Ansible to install a yum package.| [httpd](https://youtu.be/dKMHPnL3kvM?t=196) |
| [13.](https://github.com/nicholaslamon/SYS265-Final/wiki/Ansible---Remote-Managmenet#linux-local-user-add-via-ansible) | Use Ansible to add a new Linux local user can be an SSH user or one with a password. | [CentOs User Add](https://youtu.be/dKMHPnL3kvM?t=255) |
| [14.](https://github.com/nicholaslamon/SYS265-Final/wiki/Ansible---Remote-Managmenet#domain-user-add-via-ansible) | Use Ansible to add a new Windows domain user | [Domain User Add](https://youtu.be/dKMHPnL3kvM?t=338) |



# Network Topology:
![SYS 265 - Final Network Map](https://user-images.githubusercontent.com/59936853/116482712-b0639400-a853-11eb-930e-67c774c8ff14.png)
