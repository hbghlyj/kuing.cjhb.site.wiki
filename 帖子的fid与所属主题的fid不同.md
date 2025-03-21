显示这些出故障的帖子
```sql
SELECT * FROM `pre_forum_post` p JOIN pre_forum_thread t ON p.tid=t.tid WHERE p.fid != t.fid;
```

改正这些出故障的帖子
```sql
UPDATE `pre_forum_post` p JOIN pre_forum_thread t ON p.tid=t.tid SET p.fid=t.fid WHERE p.fid != t.fid;
```