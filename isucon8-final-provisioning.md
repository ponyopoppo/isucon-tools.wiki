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

# Install docker compose
sudo curl -L https://github.com/docker/compose/releases/download/1.16.1/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
curl -L https://raw.githubusercontent.com/docker/compose/$(docker-compose version --short)/contrib/completion/bash/docker-compose > t && sudo mv t /etc/bash_completion.d/docker-compose

# clone repository
git clone git@github.com:ponyopoppo/isucon8-final.git
cd isucon8-final

# Update /etc/hosts
sudo bash -c "cat << EOF >> /etc/hosts
127.0.0.1 localhost.isucon8.flying-chair.net
127.0.0.1 compose.isucon8.flying-chair.net
EOF"

# docker-compose -f webapp/docker-compose.yml -f webapp/docker-compose.mockservice.yml -f webapp/docker-compose.go.yml up -d
docker-compose -f webapp/docker-compose.yml -f webapp/docker-compose.mockservice.yml -f webapp/docker-compose.nodejs.yml up -d
docker-compose -f blackbox/docker-compose.local.yml up -d

# Go install (https://github.com/golang/go/wiki/Ubuntu)
sudo add-apt-repository ppa:longsleep/golang-backports
sudo apt update
sudo apt install golang-go

# bench install
cd bench
make init
make deps
make build
cd ..

# bench (local)
./bench/bin/bench \
    -appep=http://localhost.isucon8.flying-chair.net \
    -bankep=http://compose.isucon8.flying-chair.net:5515 \
    -logep=http://compose.isucon8.flying-chair.net:5516 \
    -internalbank=http://localhost.isucon8.flying-chair.net:5515 \
    -internallog=http://localhost.isucon8.flying-chair.net:5516

# bench (remote)
APP_HOST=
./bench/bin/bench \
    -appep=${APP_HOST} \
    -bankep=http://compose.isucon8.flying-chair.net:5515 \
    -logep=http://compose.isucon8.flying-chair.net:5516 \
    -internalbank=http://localhost.isucon8.flying-chair.net:5515 \
    -internallog=http://localhost.isucon8.flying-chair.net:5516


[[[ Some useful commands ]]]
# How to connect to mysql server from host (Reference: https://hacknote.jp/archives/30781/)
mysql -P13306 -uisucon -pisucon --host=127.0.0.1

# Stop containers
docker-compose -f webapp/docker-compose.yml -f webapp/docker-compose.mockservice.yml -f webapp/docker-compose.nodejs.yml down
docker-compose -f blackbox/docker-compose.local.yml down
```