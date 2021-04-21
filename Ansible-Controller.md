# Have MGMT02 configured and ready to go!
## Prep work:
### Install ansible on MGMT02
`sudo apt install ansible sshpass python3-paramiko`

### Install ansible on Util
`sudo apt install ansible sshpass python3-paramiko`

### Deployer User Account
1. add a user account named `deployer` on both MGMT02 and Util that has the same password
2. `deployer` should be sudo
3. Next add the following file to /etc/sudoers.d/Group1 (on both machines):


### Creating the RSA Keypair
ON MGTM02:

Navigate to /home/deployer/.ssh/ or create it and make sure you own it!

Then run this command as USER! **Do NOT run it as root or sudo**

`ssh-keygen -t rsa -C "deployer"`

Press enter for the first prompt and enter your password for the second one.

Next copy the public key to util:

`ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@util1-group1`

You should be good to go for passwordless login!


