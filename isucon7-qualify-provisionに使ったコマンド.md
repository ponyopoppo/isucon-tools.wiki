# Create isucon group/user, and add sudo priviledge
sudo groupadd isucon
sudo useradd -g isucon isucon
sudo usermod -G sudo isucon
sudo echo "isucon ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/91-isucon-user && sudo chmod 440 /etc/sudoers.d/91-isucon-user

# Use bash for isucon, and copy default .bashrc to isucon
sudo usermod -s /bin/bash isucon
sudo mkdir /home/isucon && sudo chown isucon:isucon /home/isucon
sudo -u isucon cp /home/ubuntu/{.bashrc,.profile} /home/isucon

# Copy ubuntu key to isucon
sudo -u isucon mkdir /home/isucon/.ssh
sudo cp /home/ubuntu/.ssh/authorized_keys /home/isucon/.ssh/ && sudo chown isucon:isucon /home/isucon/.ssh/authorized_keys

[[[ logout and login again as isucon ]]]

# clone repo
sudo apt install git
git clone https://github.com/isucon/isucon7-qualify.git isubata

# install mysql / nginx
sudo apt -y install mysql-server nginx

# install libraries for xbuild
sudo apt update
sudo apt install -y git curl libreadline-dev pkg-config autoconf automake build-essential libmysqlclient-dev libssl-dev python3 python3-dev python3-venv openjdk-8-jdk-headless libxml2-dev libcurl4-openssl-dev libxslt1-dev re2c bison libbz2-dev libreadline-dev libssl-dev gettext libgettextpo-dev libicu-dev libmhash-dev libmcrypt-dev libgd-dev libtidy-dev

# install go, node
cd
git clone https://github.com/tagomoris/xbuild.git
mkdir local
xbuild/node-install   -f v6.11.4 /home/isucon/local/node
xbuild/go-install     -f 1.9     /home/isucon/local/go
echo "export PATH=/home/isucon/local/go/bin:/home/isucon/go/bin:/home/isucon/local/node/bin:\$PATH" >> .profile
echo "export GOROOT=/home/isucon/local/go" >> .profile

[[[ logout and login ]]]
# bench build
go get github.com/constabulary/gb/...   # 初回のみ
cd ~/isubata/bench
gb vendor restore
make

# data generation initialization
cd ~/isubata/bench
./bin/gen-initial-dataset   #isucon7q-initial-dataset.sql.gz ができる

# database initialization
cd ~/isubata
sudo ./db/init.sh
echo "CREATE USER isucon@'%' IDENTIFIED BY 'isucon'; GRANT ALL on *.* TO isucon@'%'; CREATE USER isucon@'localhost' IDENTIFIED BY 'isucon'; GRANT ALL on *.* TO isucon@'localhost';" | sudo mysql

# data insertion
zcat ~/isubata/bench/isucon7q-initial-dataset.sql.gz | sudo mysql isubata

# nginx init
sudo cp ~/isubata/files/app/nginx.* /etc/nginx/sites-available
cd /etc/nginx/sites-enabled
sudo unlink default
sudo ln -s ../sites-available/nginx.conf  # php の場合は nginx.php.conf
sudo systemctl restart nginx

# systemctl preparation
cp /home/isucon/isubata/provisioning/allinone/roles/common/files/home/isucon/env.sh ~
sudo cp ~/isubata/files/app/isubata.nodejs.service /etc/systemd/system/

# node build
cd ~/isubata/webapp/nodejs
npm install
npm build # Is it needed?
sudo systemctl restart isubata.nodejs.service

# run bench
cd ~/isubata/bench/
./bin/bench -remotes=127.0.0.1 -output result.json

# TODO: Run two more instances and one portal instance.  Then run bench for three servers.
# TODO: Adjust bandwidth using tc command? https://webkaru.net/linux/compress-uncompress-command-list/
