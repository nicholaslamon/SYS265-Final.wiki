This sounds a lot worse than it is because now we are intermingling Windows AD with Linux's Sudoers file (which in itself is scary). However, once I stopped to think about it, it really wasn't that bad and we had laid out this throughout our time doing this final, by allowing all Domain Admins to elevate themselves to root.

To start, we need to create a group in AD. Open the AD GUI, right click and navigate to "New > Group" and then name it whatever you'd like (JUST DON'T USE SPACES IF YOU CAN AND NO SPECIAL CHARACTERS, LINUX GETS MAD).

![LinuxAdmin security group](https://user-images.githubusercontent.com/70776282/116485839-397dc980-a85a-11eb-9259-387bd42b0c3d.png)

Once that group is created, add whatever users you want to it.
