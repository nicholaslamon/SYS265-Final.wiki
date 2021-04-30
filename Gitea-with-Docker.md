
# Docker netplan
[00-instaler-config.yaml](https://github.com/nicholaslamon/SYS265-Final/blob/862c861bea1138db43150938e8c3be9d55fc152d/99-instaler-config.yaml)
```
network:
  version: 2
  ethernets:
     ens160:
       dhcp4: no
       addresses:
        - 172.16.1.16/24
       gateway4: 172.16.1.2
       nameservers:
         search: [group1.local]
         addresses: [172.16.1.12, 172.16.1.13]
```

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

**_Pro tip: ssh into the docker machine from a windows machine so that you can copy paste text into powershell._**

Create [docker-compose.yml](https://github.com/nicholaslamon/SYS265-Final/blob/e01ece64255fb1e46957ff5a75b06c4b2a82fe76/docker-compose.yml) file with `nano docker-compose.yml` and paste in the following text:

```
version: "3"

networks:
  gitea:
    external: false

services:
  server:
    image: gitea/gitea:1.14.1
    container_name: gitea
    environment:
      - USER_UID=1000
      - USER_GID=1000
      - GITEA__database__DB_TYPE=mysql
      - GITEA__database__HOST=db:3306
      - GITEA__database__NAME=gitea
      - GITEA__database__USER=gitea
      - GITEA__database__PASSWD=gitea
    restart: always
    networks:
      - gitea
    volumes:
      - ./gitea:/data
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
     ports:
       - "3000:3000"
       - "222:22"
     depends_on:
       - db
 
   db:
     image: mysql:5.7
     restart: always
     environment:
       - MYSQL_ROOT_PASSWORD=gitea
       - MYSQL_USER=gitea
       - MYSQL_PASSWORD=gitea
       - MYSQL_DATABASE=gitea
     networks:
       - gitea
     volumes:
       - ./mysql:/var/lib/mysql`
```

And then run `docker-compose up -d` and then `docker-compose ps` to make sure the process is running.

**_Pro tip: Add a firewall rule to allow port 3000/tcp._**

Once online, you can bring it down via `docker-compose down` if need be.

Gitea is accessed through a web GUI through the IP of the Docker Server and the port. For example, ours was `172.16.1.5:3000`.

## Adding a File to Gitea
Adding a file to Gitea is pretty simple. If your machine is Windows, [download Git Bash](https://git-scm.com/download/win). If it's Linux, use either `apt` or `yum` to install git. 

If on Windows, open your start menu and type in "Git Bash" and launch it. Next, clone the repo with `git clone [url]` and then navigate to that new directory:

![Git Bash on WKS02](https://user-images.githubusercontent.com/70776282/116730291-56c7aa80-a9b6-11eb-8af1-00570d3a024a.png)


Once there, move your new files to that directory and use the git commands to add it to the repo:

`git add [filename]`

`git commit -m [message]`

`git push`