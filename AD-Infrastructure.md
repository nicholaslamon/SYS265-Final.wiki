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

![image](https://user-images.githubusercontent.com/59936853/116482712-b0639400-a853-11eb-930e-67c774c8ff14.png)

## Adding Workstation 1 & 2
Once the domain controllers were setup, we were able to join both WKS01 and WKS02 to the group1.local domain.

Workstation 1:

![image](https://user-images.githubusercontent.com/70775749/114632327-7a87b280-9c8c-11eb-9013-a334e1f4cd11.png)

Workstation 2:

![image](https://user-images.githubusercontent.com/70775749/114633543-adcb4100-9c8e-11eb-876f-c9119c9e0506.png)

## Setting up Redundant AD DS

After setting up the AD server, we need to add the second AD server to MGMT01 and install the following roles/features:
![ad02 install](https://user-images.githubusercontent.com/70776282/114636337-bde61f00-9c94-11eb-9de9-3ef96e876778.png)

Once that is done, we move to setting the new AD server as a Domain Controller (check the flag at the top of the Server Manager).

In that wizard, we add it to an existing domain with our domain admin credentials, and set up the Domain Services Restore Mode password:

![setting up ad02](https://user-images.githubusercontent.com/70776282/114636852-0225ef00-9c96-11eb-9d7b-871e8a1b54e4.png)

Clicking next through most of the boxes, except to say that we are replicating AD DS records from the original AD DS server.

If you see this window, you're done!
![ad02 done](https://user-images.githubusercontent.com/70776282/114637046-706ab180-9c96-11eb-929f-e49df2a719e3.png)

## Setting up DFS

DFS or a Distributed File System is a built in Windows system that allows us to use servers as hard drives to be shared across networks, also known as "Shares." To start, configure your DFS servers via `sconfig` and domain join them, and then add them to be managed by MGMT01 (all of that should be common knowledge at this point).

Once done with add, Add Roles & Features for the servers and select "File Services" and then "DFS." Install it and twiddle your thumbs while you wait.

Once done, Navigate to the following location on MGMT01:

![MGMT DFS Shares](https://user-images.githubusercontent.com/70776282/116490289-fd9c3180-a864-11eb-948a-38f84cddd7a7.png)

Right click and select "New Share." Select "SMB Share - Quick", click Next and select your server. Come up with a name and then click Next. The rest of the wizard doesn't really matter for basic needs, so you can just jump through it.

Once everything is said and done and the dust settles, you can right click on your new share and select "Open Share" to nab the file path for all of your machines to access!$mbjA+H