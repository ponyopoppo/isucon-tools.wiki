パーミッションをすべて開放
```
GRANT ALL PRIVILEGES ON *.* TO 'root'@* IDENTIFIED BY 'root';
```
Dump
```
mysqldump -u [user name] -p -h [host name] [db name] > isucondump
mysql -uroot -p [db name] < isucondump
```

/etc/my.cnfが読み込まれない場合
- /etc/my.cnfの所有者がmysqlかどうか確認
- `echo 'show variables;' | mysql -uroot`で、設定した値が読み込まれているか確認
- symbolic linkを貼っていると、systemctlから起動した場合に読み込まれないかも。(`mysqld`から実行すると何故かうまく読み込まれた)

slow query解析
- `mysqldumpslow /var/log/mysql/mysql-slow.log`

MySQL dumpがうまくいかなかったら
- 文字コードが原因かも https://hit.hateblo.jp/entry/MYSQL/MYSQLDUMPS