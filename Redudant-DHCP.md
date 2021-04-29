## Configuring Network Settings
1. Open the DHCP VM
2. Login with Root user and default password (ch@mpl@1n!21)
3. Run `nmtui`
4. Select `edit connection`
5. Select `ens192` 
6. Change Ipv4 from `automatic` to `manual`
7. Address: `172.16.1.10/24`
8. Gateway `172.16.1.2`
9. DNS: `172.16.1.12, 172.16.1.13`
10. Domain: `group1.local`
11. Select "okay"
12. Select "back"
13. Set system hostname: `dhcp01-group1`
14. Select "ok" then "quit"
15. `systemctl restart network` 
16. Type `exit` to reload host
17. Edit /etc/resolve.conf
18. Change domain to group1.local and nameserves to `172.16.1.12` and `172.16.1.13` (this might already be done)

## Domain Join
Download dependencies
`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

Join machine to the domain
`realm join --user=group1@group1.local group1.local`

verify with realm list
`realm list`

Add domain admin to sudoers:
`vi /etc/sudoers`

Add this line to very bottom:
`%group1.local\\Domain\ Admins ALL=(ALL) ALL `


## Install/Configure DHCP 
`yum install dhcp`

Now edit the config file: [dhcpd.conf](https://github.com/nicholaslamon/SYS265-Final/blob/b5ceba819b535e143156c43e2be1e3424728684e/dhcpd.conf)

`vi /etc/dhcp/dhcpd.conf`

Add lease time:
> default-lease-time 600;
>
> max-lease-time 7200;

Add the subnet:
>subnet 172.16.1.0 netmask 255.255.255.0 {

Add range:
>  range 172.16.1.100 172.16.1.150;

Add DNS:
>  option domain-name-servers 172.16.1.12, 172.16.1.13;

Add Default Gateway:
>  option routers 172.16.1.2;
>
>}

![Example](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/dhcp.PNG)

## Redundant DHCP
Set up the second server exactly the way you did before, but substituting the host name for `dhcp02-group1` and the address to `172.16.1.11/24`