```
localhost:3306/ultrax/		https://kuing.cjhb.site/mysql/index.php?route=/table/search&db=ultrax&table=pre_forum_post

   MySQL returned an empty result set (i.e. zero rows). (Query took 0.0001 seconds.)



   Showing rows 0 - 24 (98 total, Query took 0.0022 seconds.)


SET SESSION cte_max_recursion_depth = 10000;


-- Then, you can re-run your original query:
WITH RECURSIVE number_sequence (num) AS (
  SELECT 38234
  UNION ALL
  SELECT num + 1
  FROM number_sequence
  WHERE num < 39000
)
SELECT ns.num
FROM number_sequence ns
LEFT JOIN pre_forum_post pfp ON ns.num = pfp.pid
WHERE pfp.pid IS NULL
ORDER BY ns.num;


num	
38260	
38273	
38287	
38316	
38332	
38346	
38375	
38396	
38410	
38411	
38412	
38438	
38440	
38446	
38457	
38458	
38466	
38492	
38495	
38500	
38504	
38520	
38532	
38540	
38549	
38552	
38555	
38567	
38568	
38569	
38571	
38572	
38573	
38574	
38579	
38581	
38583	
38584	
38594	
38598	
38607	
38609	
38612	
38642	
38643	
38644	
38645	
38649	
38655	
38656	
38658	
38659	
38660	
38706	
38712	
38713	
38717	
38719	
38725	
38728	
38732	
38754	
38759	
38760	
38780	
38781	
38783	
38785	
38788	
38790	
38792	
38795	
38798	
38799	
38823	
38841	
38842	
38845	
38852	
38853	
38854	
38861	
38873	
38892	
38895	
38901	
38903	
38912	
38913	
38914	
38916	
38924	
38926	
38934	
38948	
38958	
38960	
38967	
```
```sql
SET SESSION cte_max_recursion_depth = 10000;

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