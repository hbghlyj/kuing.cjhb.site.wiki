```sql
SELECT
    p.pid,
    p.comment AS actual_comment_count,
    comment_counts.calculated_comment_count
FROM
    pre_forum_post p
JOIN
    (SELECT
        pid,
        COUNT(*) AS calculated_comment_count
    FROM
        pre_forum_postcomment
    GROUP BY
        pid) AS comment_counts ON p.pid = comment_counts.pid
WHERE
    p.comment != comment_counts.calculated_comment_count;
```
Updating Post Comment Counts
```
UPDATE pre_forum_post p
JOIN (
    SELECT
        pid,
        COUNT(*) AS calculated_comment_count
    FROM
        pre_forum_postcomment
    GROUP BY
        pid
) AS comment_counts ON p.pid = comment_counts.pid
SET p.comment = comment_counts.calculated_comment_count
WHERE p.comment != comment_counts.calculated_comment_count;
```