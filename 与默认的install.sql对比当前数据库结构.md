[X3.4 升级至 X3.5](https://gitee.com/oldhuhu/DiscuzX34235/tree/master/scheme)后，数据库结构有改变。

先导出当前数据库结构，
```bash
mysqldump -h localhost --no-data  ultrax|grep -v '^\/\*![0-9]\{5\}.*\/;$' |grep -v '^--.*$' > schema.sql
```
与默认的install.sql对比。