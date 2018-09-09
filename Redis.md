## install
```
sudo yum install epel-release
wget http://rpms.famillecollet.com/enterprise/remi-release-6.rpm # 6 depends on Cent OS version
sudo rpm -Uvh remi-release-6.rpm
sudo yum --enablerepo=remi,remi-test,epel install redis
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