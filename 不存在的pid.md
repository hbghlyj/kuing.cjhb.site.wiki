```sql
-- Set a higher limit for the current session (e.g., 10000, needs to be >= 5325 for your range)
SET SESSION cte_max_recursion_depth = 10000;

-- Then, you can re-run your original query:
WITH RECURSIVE number_sequence (num) AS (
  SELECT 38234
  UNION ALL
  SELECT num + 1
  FROM number_sequence
  WHERE num < 62526
)
SELECT ns.num
FROM number_sequence ns
LEFT JOIN pre_forum_post pfp ON ns.num = pfp.pid
WHERE pfp.pid IS NULL
ORDER BY ns.num;
```