```
sudo apt-get update
sudo apt-get install -y emacs

# docker install (https://docs.docker.com/engine/install/ubuntu/)
sudo apt-get remove docker docker-engine docker.io containerd runc
sudo apt-get install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io

# Make ubuntu user run docker command
sudo usermod -aG docker ubuntu

[[[ logout and login.  Use `ssh -A` to use ssh-agent ]]]
# Verify docker command can be run by ubuntu user.
docker run hello-world

sudo systemctl enable docker
```