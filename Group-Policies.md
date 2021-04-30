# GPO Wallpaper

1. Open group policy on MGMT01 by clicking "Tools" and then "Group Policy Management" 
2. Navigate to your domain and click the drop down titled "Group Policy Objects"
3. Right click on that and click "New" to make an new object
4. Edit that object and navigate to "File" as shown below:

![image](https://user-images.githubusercontent.com/70775749/116322969-1cc69080-a78b-11eb-9740-223a3fd62fe2.png)

5. Add the source and destination of the file you want for the object
6. Follow this path within the object "User Configuration > Policies > Administrative Templates > Desktop > Desktop"
7. Enable the "Desktop" folder and fill in the file path with the one specified earlier as shown below:

![image](https://user-images.githubusercontent.com/70775749/116323157-6fa04800-a78b-11eb-8a99-ec998779cf18.png)

8. Go back to original GPO menu and right click your domain name and click "Link existing GPO:"
9. Select the object you made
10. Apply these changes and wait a few minutes for them to update. You should now have your GPO wallpaper!

![image](https://user-images.githubusercontent.com/70775749/116327908-c3179380-a795-11eb-98d1-f66c2b254882.png)


# Workstation RDP
For this, create a new GPO and link it to the domain in a similar fashion to the wallpaper GPO. Add RDP permissions to allow connections. Save the GPO and enforce it on the domain by right clicking it and clicking "Enforce".

![image](https://user-images.githubusercontent.com/70775749/116330532-ba29c080-a79b-11eb-898b-8d06ed7a717c.png)


Once that is done, you will be able to RDP into the other workstation(s).

![image](https://user-images.githubusercontent.com/70775749/116330620-e8a79b80-a79b-11eb-96e3-afa96bf176ef.png)

# Profiles on DFS
For this, create a new GPO and add the user config to store the user's profile to a remote location and then add the path to the DFS share to the file path location.

![image](https://user-images.githubusercontent.com/70775749/116733203-cee39f80-a9b9-11eb-94a0-06317d2b6d11.png)

Once that is done, whenever a user signs into either of the workstations, their roaming profile and home directory are moved to the DFS share.

![image](https://user-images.githubusercontent.com/70775749/116733315-ef135e80-a9b9-11eb-9894-cf640b5cdce3.png)

