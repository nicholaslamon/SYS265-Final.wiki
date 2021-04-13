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
10: Domain: `group1.local`

## Launching DHCP 