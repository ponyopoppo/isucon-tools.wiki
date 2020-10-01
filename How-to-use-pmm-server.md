## Server side install
```
# install docker first

# pmm-server (https://www.percona.com/doc/percona-monitoring-and-management/deploy/server/docker.setting-up.html)
docker create \
   -v /opt/prometheus/data \
   -v /opt/consul-data \
   -v /var/lib/mysql \
   -v /var/lib/grafana \
   --name pmm-data \
   percona/pmm-server:latest /bin/true

docker run -d \
   -p 80:80 \
   --volumes-from pmm-data \
   --name pmm-server \
   --restart always \
   percona/pmm-server:latest
```

## Client side install
```
# pmm-admin
# https://www.percona.com/doc/percona-repo-config/percona-release.html#deb-based-gnu-linux-distributions, 
sudo apt-get update
sudo apt-get install -y wget gnupg2 lsb-release
wget https://repo.percona.com/apt/percona-release_latest.generic_all.deb
sudo dpkg -i percona-release_latest.generic_all.deb
sudo apt-get update

# https://www.percona.com/doc/percona-monitoring-and-management/deploy/client/apt.html#install-client-apt
sudo apt-get install -y pmm-client

# Register mysql client using pmm-admin (https://www.percona.com/doc/percona-monitoring-and-management/deploy/index.html#deploy-pmm-server-installing)
sudo pmm-admin config --server ec2-54-150-181-14.ap-northeast-1.compute.amazonaws.com
sudo pmm-admin add mysql --port 13306 --user root --password root --host 127.0.0.1
sudo pmm-admin list

# Add following lines in my.cnf. (CAUTION!! After test, performance_schema/slow_query_log must be turned off)
# https://www.percona.com/doc/percona-monitoring-and-management/conf-mysql.html
performance_schema=ON
log_output=file
slow_query_log=ON
long_query_time=0
log_slow_admin_statements=ON
log_slow_slave_statements=ON
innodb_monitor_enable=all
```