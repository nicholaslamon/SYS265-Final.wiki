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