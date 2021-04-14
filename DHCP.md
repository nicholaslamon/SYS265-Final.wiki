## Configuring Network Settings
1. Open the DHCP VM
2. Login with Root user and default password (ch@mpl@1n!21)
3. Run `nmtui`
4. Select `edit connection`
5. Select `ens192` 
6. Change Ipv4 from `automatic` to `manual`
7. Address: `10.0.5.3/24`
8. Gateway `10.0.5.2`
9. DNS: `10.0.5.5`
10. Domain: `group1.local`
11. Select "okay"
12. Select "back"
13. Set system hostname: `dhcp01-group1`
14. Select "ok" then "quit"
15. `systemctl restart network` 
16. Type `exit` to reload host
17. Edit /etc/resolve.conf
18. Change domain to group1.local and nameserves to `10.0.5.5` and `10.0.5.6`

## Domain Join
Download dependencies
`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

Join machine to the domain
`realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local`

verify with realm list
`realm list`

Add domain admin to sudoers:
`vi /etc/sudoers`

Add this line to very bottom:
`%group1.local\\Domain\ Admins ALL=(ALL) ALL `


## Install/Configure DHCP 
`yum install dhcp`

Now edit the config file

`vi /etc/dhcp/dhcpd.conf`

Add lease time:
> default-lease-time 600;
>
> max-lease-time 7200;

Add the subnet:
>subnet 10.0.5.0 netmask 255.255.255.0 {

Add range:
>  range 10.0.5.50 10.0.5.100;

Add DNS:
>  option domain-name-servers 10.0.5.5, 10.0.5.6;

Add Default Gateway:
>  option routers 10.0.5.2;
>
>}

![Example](https://raw.githubusercontent.com/nicholaslamon/SYS265-Final/main/dhcp_config.png)