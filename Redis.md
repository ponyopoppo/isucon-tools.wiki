## install
```
sudo apt-get install redis
```


## commands
https://redis.io/commands

## node.js
https://github.com/luin/ioredis
```
const Redis = require('ioredis');
const redis = new Redis();

redis.set('foo', 'bar')
.then(() => redis.get('foo'))
.then(ret => console.log(ret))
```