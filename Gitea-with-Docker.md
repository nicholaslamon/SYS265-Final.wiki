## Docker Install

The Docker installation isn't awful but has some lengthy commands. Input the following commands in order:

1. `sudo apt update`
2. `sudo apt install apt-transport-https ca-certificates curl software-properties-common`
3. `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
4. `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`
5. `sudo apt update`
6. `apt-cache policy docker-ce`
7. `sudo apt install docker-ce`
8. `sudo apt install docker-compose`

Once all of those have been ran, you can run `sudo systemctl status docker` to make sure the docker daemon is running, and if it is online, you're good to move on to installing Gitea! (If it isn't, just run `sudo systemctl start docker`)

## Installing Gitea via Docker

Start by creating a directory for Gitea via `mkdir gitea` and then navigating to that directory via `cd gitea`.

Next, create a yml file