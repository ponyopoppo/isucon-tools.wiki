## インストール
```
curl -sL https://rpm.nodesource.com/setup_10.x | bash -
sudo yum install -y gcc-c++ make
sudo yum install -y nodejs

sudo npm config set strict-ssl false
sudo npm install --global yarn n
sudo n latest
```