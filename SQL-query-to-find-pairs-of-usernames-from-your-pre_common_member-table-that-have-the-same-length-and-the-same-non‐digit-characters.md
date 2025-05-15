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