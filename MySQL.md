## パーミッションをすべて開放
```
GRANT ALL PRIVILEGES ON *.* TO 'root'@* IDENTIFIED BY 'root';
```

## Dump
```
mysqldump -u [user name] -p -h [host name] [db name] > isucondump
mysql -uroot -p [db name] < isucondump
```

## /etc/my.cnfが読み込まれない場合
- /etc/my.cnfの所有者がmysqlかどうか確認
- `echo 'show variables;' | mysql -uroot`で、設定した値が読み込まれているか確認
- my.cnfの優先順位をもとにどのmy.cnfが呼ばれているかを確認する [参考資料](https://blogenist.jp/2020/03/21/10345/)
- symbolic linkを貼っていると、systemctlから起動した場合に読み込まれないかも。(`mysqld`から実行すると何故かうまく読み込まれた)

## slow query解析
- `mysqldumpslow /var/log/mysql/mysql-slow.log`

## MySQL dumpがうまくいかなかったら
- 文字コードが原因かも https://hit.hateblo.jp/entry/MYSQL/MYSQLDUMPS

## MySQL8 Install
```
wget https://dev.mysql.com/get/mysql-apt-config_0.8.13-1_all.deb
sudo dpkg -i mysql-apt-config_0.8.13-1_all.deb
sudo apt-get update
sudo apt-get install mysql-server -y
```

## MySQL8 注意点
- grantするときにはuserが先に存在しなければならない。
```
select user, host from mysql.user;
create user 'root'@'%' identified by 'root';
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' with grant option;
```
## コネクションの上限を変える
```
set global max_connections = 3000;
```
再起動すると設定がもとに戻るので注意！

## 分離レベルの変更

| 分離レベル | ダーティリード | ファジーリード | ファントムリード |
| :---- | :----: | :----: | :----: |
| READ UNCOMMITTED | ○ | ○ | ○ |
| READ COMMITTED | × | ○ | ○ |
| REPEATABLE READ (デフォルト) | × | × | ○ |
| SERIALIZABLE | × | × | × |
```
set GLOBAL transaction isolation level READ UNCOMMITTED;
SELECT @@global.transaction_ISOLATION; ## 確認する
```