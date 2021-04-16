## Assigning Interfaces
1. Within vSphere, set Network adapter 1 to the WAN and Network adapter 2 to the LAN
2. Start the firewall 
3. Select option `1` in the pfsense menu
4. Set WAN to em0 and LAN to em1. 
> WAN -> em0
>
> LAN -> em1

## Setting interface IP address

WAN:
1. Select option `2` in the pfsense menu
2. Select the WAN interface
3. DO NOT configure DHCP.
4. Configure IPv4. Address: 10.0.17.10/24
5. Gateway: 10.0.17.2. 
6. Do not use  HTTP for the GUI. 

LAN:
1. Select option `2` in the pfsense menu
2. Select the LAN interface
3. DO NOT configure DHCP.
4. LAN IP address:  172.16.1.2.
5. Select "no" on everything else.

> WAN -> em0    -> 10.0.17.10/24
>
> LAN -> em1    ->  172.16.1.2/24