SQL query to find pairs of usernames from your `pre_common_member` table that have the same length and the same non-digit characters. For example, `ym2025` and `ym2106` would be a match.

Here's a SQL query that should accomplish this. This query assumes you are using a SQL dialect that supports `REGEXP_REPLACE` (like MySQL 8.0+, MariaDB 10.0.5+, or PostgreSQL). If you're using a different SQL system, the function for removing digits might have a different name.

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
    AND t1.uid < t2.uid;
```

**Explanation:**

1.  `SELECT t1.username AS username1, t2.username AS username2`: This selects the pair of usernames that match the criteria.
2.  `FROM pre_common_member t1 JOIN pre_common_member t2`: This performs a self-join on your table, allowing you to compare rows with each other.
3.  `LENGTH(t1.username) = LENGTH(t2.username)`: This condition ensures that both usernames have the same length.
4.  `REGEXP_REPLACE(t1.username, '[0-9]', '') = REGEXP_REPLACE(t2.username, '[0-9]', '')`:
    *   `REGEXP_REPLACE(username, '[0-9]', '')` removes all digit characters (0-9) from the username.
    *   This condition then checks if the non-digit parts of both usernames are identical.
5.  `t1.uid < t2.uid`: This condition is important to:
    *   Avoid listing the same pair twice (e.g., `ym2025, ym2106` and `ym2106, ym2025`).
    *   Avoid matching a username with itself.

If your SQL database doesn't support `REGEXP_REPLACE` or uses a different syntax for regular expression replacement, please let me know which database system you are using (e.g., older MySQL, SQL Server, Oracle), and I can try to provide a more specific alternative.