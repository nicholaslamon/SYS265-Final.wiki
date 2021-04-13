Configuring the AD server is as normal:

1. Use `sconfig` to configure network settings as well as hostname.
2. Use powershell on the Core Server to install AD DS and set up a domain:
 `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` & `Install-ADDSForest -DomainName group1.local`
4. Add the server on MGMT01 and install management tools.
5. Set up DNS and add a Domain User/Admin with AD DS