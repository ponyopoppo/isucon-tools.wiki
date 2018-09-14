## install
```
CENT_OS_VERSION=$(cat /etc/redhat-release | sed -e 's/.*\s\([0-9]\)\..*/\1/')
wget http://rpms.famillecollet.com/enterprise/remi-release-${CENT_OS_VERSION}.rpm # 6 depends on Cent OS version
sudo rpm -Uvh remi-release-${CENT_OS_VERSION}.rpm
sudo yum --enablerepo=remi,remi-test,epel install redis -y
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