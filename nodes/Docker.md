
# Docker

Docker is a tool for creating, running, and manipulating containers.

---
A *container* is like a lightweight, portable mini-computer (or mini-OS) that runs your app - with *all its dependencies bundled in*. This means it works *exactly the same* everywhere: on your laptop, your colleague's machine, or a cloud server.

It is different from a VM by being lightweight, boots in seconds, shares the same OS as its host, and the performance is near-native.

### Key concepts:
- Image - A snapshot of a container (like a template). You can think of it like a class in OOP.
- Container - A running instance of an image (like an object)
- Dockerfile - A script that defines how to build an image (what OS, what to install, etc.)
 - Docker Hub - A public registry where you can download prebuilt images (like Ubuntu, Node.js, MySQL, etc.)

### Common use cases:
- running services like PostgreSQL, Redis, or Nginx
- creating isolated dev envs
- deploying microservices
- running different app versions side by side


Example *Dockerfile* for a Node.js app:
``` dockerfile
FROM node:18
WORKDIR /app
COPY . .
RUN npm install
CMD ["npm", "start"]
```

then you'd build it like:

``` docker
docker build -t my-app .
docker run -p 3000:3000 my-app
```

### Installing Docker on linux

```bash
# install required dependencies
sudo apt update
sudo apt install ca-certificates curl

# add Docker's official GPG key
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc


# add Docker repo
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# install Docker engine and Docker compose
sudo apt update

sudo apt install docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin


# start docker service and configure it to start automatically on boot
sudo systemctl enable --now docker

# check if its running
sudo systemctl status docker


# run docker without sudo
sudo usermod -aG docker $USER
newgrp docker


# check installation
docker --version
docker compose version


# run an actual application
docker run -d --name nginx -p 127.0.0.1:8080:80 nginx
```











> if `docker ps` command gives you permission error do the following:
```bash
# add your user to the docker group
sudo usermod -aG docker $USER

# reload group membership by either closing the terminal, logging out of ubuntu and logging back in
# or run the below command to apply immediately (temporary shell)
newgrp docker

# verify socket permission
ls -l /var/run/docker.sock
```
