## インストール
```
curl -sL https://rpm.nodesource.com/setup_10.x | bash -
sudo yum install -y gcc-c++ make
sudo yum install -y nodejs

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