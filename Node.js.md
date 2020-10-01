## インストール Ubnutu 18
```bash
curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
curl -sL https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt update -y
sudo apt install nodejs yarn build-essential -y
# Typescript
sudo npm i -g ts-node typescript
```

## インストール CentOS
```bash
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
```JavaScript
const cluster = require("cluster");
const numCPUs = require("os").cpus().length;

if (cluster.isMaster) {
  console.log(`Master ${process.pid} is running`);
  for (let i = 0; i < numCPUs; i++) cluster.fork();
  cluster.on("exit", (worker) => {
    console.log(`worker ${worker.process.pid} died`);
  });
} else {
  console.log("child started");
  require("./index"); // ファイル名に注意
}
```

### セッションをredisで共有したい場合
```
yarn add redis connect-redis
```
```TypeScript
import * as connectRedis from 'connect-redis';
import * as redis from 'redis';
import * as session from 'express-session';

const redisClient = redis.createClient({
    host: 'redis',
    port: 6379,
    prefix: 'sid:',
});
const RedisStore = connectRedis(session);

app.use(
    session({
        secret: 'isutrain', // ここは変える
        cookie: {}, // ここも変える可能性あり
        store: new RedisStore({
            client: redisClient,
        }),
    })
);
```