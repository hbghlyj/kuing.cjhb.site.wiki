显示这些故障的1楼帖子
```sql
SELECT * FROM `pre_forum_post` p JOIN pre_forum_thread t ON p.tid=t.tid WHERE p.first=1 AND p.fid != t.fid;
```