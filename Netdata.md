CPU使用率とかメモリ使用率とか色々出してくれるダッシュボード。
デフォルトのポートは19999
## インストール
```
yes "" | bash <(curl -Ss https://my-netdata.io/kickstart.sh)
```

## MySQLの監視設定
### `/etc/netdata/python.d/mysql.conf`を編集（user, passは適切なものを選ぶ）
```
local:
    user: 'isucari'
    pass: 'isucari'
```
### 必要なものをインストールし、再起動
```shell
sudo apt-get install -y python2.7-mysqldb default-libmysqlclient-dev build-essential
sudo systemctl restart netdata
```