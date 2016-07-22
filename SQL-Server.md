#SQL Server  
  
###OFFSET、LIMIT句に相当するには  
  
SQL Serverでは、OFFSET, LIMIT句が使えない  
→"SELECT TOP {取得件数} * FROM ...."の形式で取得件数を制御する。  
  
例)userテーブルから１０件取得する。  
  
`SELECT TOP 10 * FROM user;`  
  
101〜200件目のみ取得する場合は、ROW_NUMBER()関数を使用して番号から取得件数を制限する。  
  
`SELECT * FROM 
(SELECT * ROW_NUMBER() OVER (ORDER BY ID) AS rownum FROM user) AS usr 
WHERE rounum BETWEEN 101 AND 200 
ORDER BY rownum;`  

参考  
[SQLServerで、MySQLのLIMIT句、OFFSET句みたいなもの](http://qiita.com/domekichi/items/586ef7d9228af28f2758)  
[SQL ServerでSELECT文の取得件数を制限し、任意の件数を取得する](http://itmemo.net-luck.com/sql-server-select-limit/)