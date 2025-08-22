```sql
SELECT authorid,
       COUNT(DISTINCT FROM_UNIXTIME(dateline, '%Y-%m-%d')) AS points
FROM pre_forum_post
GROUP BY authorid;
```