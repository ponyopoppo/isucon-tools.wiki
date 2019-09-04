## install Ubnutu 18
```
sudo apt install redis -y
```

## install CentOS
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

## redis.conf
```
bind 0.0.0.0

daemonize no
supervised no
port 6379
unixsocket /tmp/redis.sock
unixsocketperm 700
tcp-backlog 511
timeout 0
tcp-keepalive 0
loglevel warning

pidfile /var/run/redis_6379.pid

stop-writes-on-bgsave-error no
rdbcompression no
rdbchecksum no
dbfilename dump.rdb
save 60 1
save 30 100
save 20 1000
save 10 10000
dir /var/lib/redis

appendonly yes
activerehashing yes

maxmemory 4g
maxmemory-policy noeviction
protected-mode no
```

## GUI client
medis: https://github.com/luin/medis