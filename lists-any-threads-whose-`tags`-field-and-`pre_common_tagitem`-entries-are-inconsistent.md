Provided a SQL query that compares the number of tag entries stored in the `pre_forum_thread.tags` field (each tag stored as `tagid,tagname` and separated by tab characters) with the number of rows in `pre_common_tagitem` for each thread. Any thread whose tag counts do not match is flagged as inconsistent.
```sql
SELECT
    t.tid,
    t.tags,
    (CHAR_LENGTH(t.tags) - CHAR_LENGTH(REPLACE(t.tags, '\t', ''))) AS tag_cnt_in_thread,
    COUNT(i.tagid) AS tag_cnt_tagitem
FROM pre_forum_thread AS t
LEFT JOIN pre_common_tagitem AS i
       ON i.itemid = t.tid AND i.idtype = 'tid'
WHERE t.tags <> ''
GROUP BY t.tid, t.tags
HAVING tag_cnt_in_thread <> tag_cnt_tagitem;
```