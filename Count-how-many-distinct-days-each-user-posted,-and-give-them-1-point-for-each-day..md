```sql
SELECT authorid,
       COUNT(DISTINCT FROM_UNIXTIME(dateline, '%Y-%m-%d')) AS points
FROM pre_forum_post
GROUP BY authorid;
```
ensures that if a user posts multiple times on the same day, that day counts only once.