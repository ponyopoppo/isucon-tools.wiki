## インストール Ubnutu 18
```
curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
curl -sL https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt update
sudo apt install nodejs yarn build-essential -y
# Typescript
sudo npm i -g ts-node typescript
```

## インストール CentOS
```
curl -sL https://rpm.nodesource.com/setup_12.x | sudo bash -
sudo yum install -y gcc-c++ make nodejs npm

sudo npm config set strict-ssl false
sudo npm install --global yarn n
sudo n latest
sudo cp $(sudo which node) $(sudo which node)_original
sudo cp $(sudo n which latest) $(sudo which node)
```

## マルチプロセス
`cluster.js`
```
const cluster = require('cluster');
const http = require('http');
const numCPUs = require('os').cpus().length;

if (cluster.isMaster) {
    console.log(`Master ${process.pid} is running`);
    for (let i = 0; i < numCPUs; i++) cluster.fork();
    cluster.on('exit', (worker, code, signal) => {
        console.log(`worker ${worker.process.pid} died`);
    });
} else {
    require('./index.js'); // ファイル名に注意
}
```