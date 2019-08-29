パーミッションをすべて開放
```
GRANT ALL PRIVILEGES ON *.* TO 'root'@* IDENTIFIED BY 'root';
```
Dump
```
mysqldump -u [user name] -p -h [host name] [db name] > isucondump
mysql -uroot -p [db name] < isucondump
```