## Configuring the AD Server

The AD Server is in Windows Server Core meaning no easy-to-use GUI but rather commandline. The following steps are used to configure it:

1. Use `sconfig` to configure network settings as well as hostname.
![sconfig for AD](https://user-images.githubusercontent.com/70776282/116321783-bf314480-a788-11eb-984b-bee34c587a82.png)
2. Use powershell on the Core Server to install AD DS and set up a domain:
 `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` & `Install-ADDSForest -DomainName group1.local`
4. Add the server on MGMT01 and install management tools via the "Add Roles & Features" menu.
![adding ad01](https://user-images.githubusercontent.com/70776282/116321991-251dcc00-a789-11eb-9d40-bdc79f6395f7.png)

5. Add the DNS role to AD01 and then configure our lookup zones (both forward and reverse). Then create a Domain Admin and maybe a few users.

## After AD01 is Configured

Once all of that is done, we can start adding machines to the domain and build up our infrastructure. Adding workstations to the domain and then creating AD records for them, setting up and configuring DHCP, Redundant AD DS, Ansible, and Docker, among other things. The network map looks like the following image:

![SYS 265 - Final Network Map](https://user-images.githubusercontent.com/70776282/116324072-62845880-a78d-11eb-9bd5-b2717d47bcd1.png)


## Setting up Redundant AD DS

After setting up the AD server, we need to add the second AD server to MGMT01 and install the following roles/features:
![ad02 install](https://user-images.githubusercontent.com/70776282/114636337-bde61f00-9c94-11eb-9de9-3ef96e876778.png)

Once that is done, we move to setting the new AD server as a Domain Controller (check the flag at the top of the Server Manager).

In that wizard, we add it to an existing domain with our domain admin credentials, and set up the Domain Services Restore Mode password:

![setting up ad02](https://user-images.githubusercontent.com/70776282/114636852-0225ef00-9c96-11eb-9d7b-871e8a1b54e4.png)

Clicking next through most of the boxes, except to say that we are replicating AD DS records from the original AD DS server.

If you see this window, you're done!
![ad02 done](https://user-images.githubusercontent.com/70776282/114637046-706ab180-9c96-11eb-929f-e49df2a719e3.png)
