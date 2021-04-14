## Configuring the AD server is as normal:

1. Use `sconfig` to configure network settings as well as hostname.
2. Use powershell on the Core Server to install AD DS and set up a domain:
 `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` & `Install-ADDSForest -DomainName group1.local`
4. Add the server on MGMT01 and install management tools.
5. Set up DNS and add a Domain User/Admin with AD DS


***


## Setting up Redundant AD DS

After setting up the AD server, we need to add the second AD server to MGMT01 and install the following roles/features:
![ad02 install](https://user-images.githubusercontent.com/70776282/114636337-bde61f00-9c94-11eb-9de9-3ef96e876778.png)

Once that is done, we move to setting the new AD server as a Domain Controller (check the flag at the top of the Server Manager).

In that wizard, we add it to an existing domain with our domain admin credentials, and set up the Domain Services Restore Mode password:
