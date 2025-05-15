SQL query to find pairs of usernames from your `pre_common_member` table that have the same length and the same non-digit characters. For example, `ym2025` and `ym2106` would be a match.

```sql
SELECT 
    t1.username AS username1, 
    t2.username AS username2
FROM 
    pre_common_member t1
JOIN 
    pre_common_member t2 
ON 
    LENGTH(t1.username) = LENGTH(t2.username)
    AND REGEXP_REPLACE(t1.username, '[0-9]', '') = REGEXP_REPLACE(t2.username, '[0-9]', '')
    AND REGEXP_REPLACE(t1.username, '[0-9]', '') <> ''
    AND REGEXP_REPLACE(t2.username, '[0-9]', '') <> ''
    AND t1.uid < t2.uid;
```


username1 | username2 
-- | --
hao123 | hao124
liwei138662 | liwei186667
lq98123 | lq11010
singular89 | singular90
V0021 | V3680
xyly520 | xyly521
xyly520 | xyly522
xyly520 | xyly523
xyly520 | xyly524
xyly520 | xyly525
xyly521 | xyly522
xyly521 | xyly523
xyly521 | xyly524
xyly521 | xyly525
xyly522 | xyly523
xyly522 | xyly524
xyly522 | xyly525
xyly523 | xyly524
xyly523 | xyly525
xyly524 | xyly525

<!--EndFragment-->
</body>
</html>[username1](https://kuing.cjhb.site/mysql/index.php?route=/sql&db=ultrax&table=t1&sql_query=SELECT+%0D%0A++++t1.username+AS+username1%2C+%0D%0A++++t2.username+AS+username2%0D%0AFROM+%0D%0A++++pre_common_member+t1%0D%0AJOIN+%0D%0A++++pre_common_member+t2+%0D%0AON+%0D%0A++++LENGTH%28t1.username%29+%3D+LENGTH%28t2.username%29%0D%0A++++AND+REGEXP_REPLACE%28t1.username%2C+%27%5B0-9%5D%27%2C+%27%27%29+%3D+REGEXP_REPLACE%28t2.username%2C+%27%5B0-9%5D%27%2C+%27%27%29%0D%0A++++AND+REGEXP_REPLACE%28t1.username%2C+%27%5B0-9%5D%27%2C+%27%27%29+%3C%3E+%27%27%0D%0A++++AND+REGEXP_REPLACE%28t2.username%2C+%27%5B0-9%5D%27%2C+%27%27%29+%3C%3E+%27%27%0D%0A++++AND+t1.uid+%3C+t2.uid++%0AORDER+BY+%60username1%60+ASC&sql_signature=4ba47c6d3f58b495b529bb49c15954b3d6bd4df6abf51ad91798fc20b1783d44&session_max_rows=25&is_browse_distinct=0)
[username2](https://kuing.cjhb.site/mysql/index.php?route=/sql&db=ultrax&table=t1&sql_query=SELECT+%0D%0A++++t1.username+AS+username1%2C+%0D%0A++++t2.username+AS+username2%0D%0AFROM+%0D%0A++++pre_common_member+t1%0D%0AJOIN+%0D%0A++++pre_common_member+t2+%0D%0AON+%0D%0A++++LENGTH%28t1.username%29+%3D+LENGTH%28t2.username%29%0D%0A++++AND+REGEXP_REPLACE%28t1.username%2C+%27%5B0-9%5D%27%2C+%27%27%29+%3D+REGEXP_REPLACE%28t2.username%2C+%27%5B0-9%5D%27%2C+%27%27%29%0D%0A++++AND+REGEXP_REPLACE%28t1.username%2C+%27%5B0-9%5D%27%2C+%27%27%29+%3C%3E+%27%27%0D%0A++++AND+REGEXP_REPLACE%28t2.username%2C+%27%5B0-9%5D%27%2C+%27%27%29+%3C%3E+%27%27%0D%0A++++AND+t1.uid+%3C+t2.uid++%0AORDER+BY+%60username2%60+ASC&sql_signature=0bc21d5499110f08d0c3120efbfa18db274b4cbc00697508cdf89a444659f6f4&session_max_rows=25&is_browse_distinct=0)
hao123
hao124
liwei138662
liwei186667
lq98123
lq11010
singular89
singular90
V0021
V3680
xyly520
xyly521
xyly520
xyly522
xyly520
xyly523
xyly520
xyly524
xyly520
xyly525
xyly521
xyly522
xyly521
xyly523
xyly521
xyly524
xyly521
xyly525
xyly522
xyly523
xyly522
xyly524
xyly522
xyly525
xyly523
xyly524
xyly523
xyly525
xyly524
xyly525