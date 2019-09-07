## install Ubnutu 18
```
mkdir /etc/redis
nano /etc/redis/redis.conf # paste default config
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
Ubuntu 18 default
```
bind 0.0.0.0
protected-mode yes
port 6379
tcp-backlog 511
timeout 0
tcp-keepalive 300
daemonize yes
supervised no
pidfile /var/run/redis/redis-server.pid
loglevel notice
logfile /var/log/redis/redis-server.log
databases 16
always-show-logo yes
save 900 1
save 300 10
save 60 10000
stop-writes-on-bgsave-error yes
rdbcompression yes
rdbchecksum yes
dbfilename dump.rdb
dir /var/lib/redis
slave-serve-stale-data yes
slave-read-only yes
repl-diskless-sync no
repl-diskless-sync-delay 5
repl-disable-tcp-nodelay no
slave-priority 100
lazyfree-lazy-eviction no
lazyfree-lazy-expire no
lazyfree-lazy-server-del no
slave-lazy-flush no
appendonly no
appendfilename "appendonly.aof"
appendfsync everysec
no-appendfsync-on-rewrite no
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
aof-load-truncated yes
aof-use-rdb-preamble no
lua-time-limit 5000
slowlog-log-slower-than 10000
slowlog-max-len 128
latency-monitor-threshold 0
notify-keyspace-events ""
hash-max-ziplist-entries 512
hash-max-ziplist-value 64
list-max-ziplist-size -2
list-compress-depth 0
set-max-intset-entries 512
zset-max-ziplist-entries 128
zset-max-ziplist-value 64
hll-sparse-max-bytes 3000
activerehashing yes
client-output-buffer-limit normal 0 0 0
client-output-buffer-limit slave 256mb 64mb 60
client-output-buffer-limit pubsub 32mb 8mb 60
hz 10
aof-rewrite-incremental-fsync yes
```

## GUI client
medis: https://github.com/luin/medis