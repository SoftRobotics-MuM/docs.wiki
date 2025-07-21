
## Install Docker engine
following [UR Tutorials](https://docs.universal-robots.com/tutorials/ps5-urcap-tutorials/dev-env-setup/docker-setup.html)
### uninstall old versions of Docker engine
```
sudo apt-get remove docker docker-engine docker.io containerd runc
```
### set up the Docker repository
* update apt package index
```
sudo apt-get update
```
* install packages to allow use of repositories over https
```
sudo apt-get install apt-transport-https ca-certificates curl gnupg lsb-release
```
* add Dockers GPG key
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```
* set up the stable repository
```
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### install Docker engine
* update apt packege index again
```
sudo apt-get update
```
* install the latest version of Docker Engine, Docker CLI, and containerd
```
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

### start and enable Docker
* start Docker
```
sudo systemctl start docker
```
* autostart Docker at boot
```
sudo systemctl enable docker
```

### verify installation
* check Docker version
```
sudo docker --version
```
* run a test container
```
sudo docker run hello-world
```

### manage Docker as non-root user
* create the docker group if it does not exist (it most likely does)
```
sudo groupadd docker
```
* add current user to the group
```
sudo usermod -aG docker $USER
```
* log out and log in for group membership to take effect 
