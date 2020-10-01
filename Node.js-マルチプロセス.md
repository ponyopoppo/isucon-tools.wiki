### セットアップ
`cluster.js` or `cluster.ts`を作る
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