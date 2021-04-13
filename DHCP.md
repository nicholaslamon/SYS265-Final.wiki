## Configuring Network Settings
1. Open the DHCP VM
2. Login with Root user and default password (the champain21 one)
3. Run `nmtui`
4. Select `edit connection`
5. Select `ens192` 
6. Change Ipv4 from `automatic` to `manual`
7. Address: `10.0.5.3/24`
8. Gateway `10.0.5.2`
9. DNS: `10.0.5.5`
10. Domain: `group1.local`
11. Double check that "automatically connect" is checked
12. Select "okay"
13. Select "back"
14. Set system hostname: `dhcp01-group1`
17. Select "ok" then "quit"
18. `systemctl restart network` 
19. Type `exit` to reload host

## Launching DHCP 