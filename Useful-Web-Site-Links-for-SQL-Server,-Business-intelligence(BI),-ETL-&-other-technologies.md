# SQL Server 

**Indexes** :
* https://www.mssqltips.com/sqlservertip/1206/understanding-sql-server-indexing/

* https://www.codeproject.com/Articles/837192/B-tree-Indexes

* https://www.sqlpassion.at/archive/2015/06/29/primary-key-vs-clustered-index/

**SQL training** :
* https://winand.at/

**While loop** :
* https://docs.microsoft.com/en-us/sql/t-sql/language-elements/while-transact-sql

* https://stackoverflow.com/questions/6069024/syntax-of-for-loop-in-sql-server

**Offset** :
* https://technet.microsoft.com/en-us/library/gg699618(v=sql.110).aspx

**Stored Procedure** :
* https://www.codeproject.com/Articles/414272/Stored-Procedures-DO-NOT-increase-performance

* http://www.c-sharpcorner.com/UploadFile/ca2535/insert-update-and-delete-using-stored-procedure-in-sql-ser/

* http://www.c-sharpcorner.com/UploadFile/rohatash/select-insert-update-delete-using-stored-procedure-in-sql/

* https://www.w3resource.com/sql/sql-procedure.php

**Functions** :
* http://www.c-sharpcorner.com/UploadFile/b926a6/function-operation-in-sql-database/

* http://www.c-sharpcorner.com/UploadFile/3194c4/user-defined-functions-in-sql-server/
 
* http://www.c-sharpcorner.com/UploadFile/37db1d/creating-and-managing-user-defined-functions-in-sql-server-2008/

**Functions vs Procedure** : 
* https://stackoverflow.com/questions/1179758/function-vs-stored-procedure-in-sql-server

**Transaction** : 
* http://www.c-sharpcorner.com/UploadFile/84c85b/understanding-transactions-in-sql-server/

**How-to-update-two-or-more-tables** : 
* http://thewebthought.blogspot.com/2011/11/sql-how-to-update-two-or-more-tables-at.html

**Can-we-create-two-tables-with-same-name** : 
* http://www.techbrothersit.com/2015/03/can-we-create-two-tables-with-same-name.html

**SQL server** :
* http://searchsqlserver.techtarget.com/feature/Using-the-ORDER-BY-clause-of-the-SELECT-query-in-SQL

* https://msbiskills.com/2018/01/

**Multiple foreign keys** : 
* https://www.sqlservercentral.com/Forums/Topic1540629-3077-1.aspx

* https://stackoverflow.com/questions/2865662/sql-alter-add-multiple-fks

**Update multiple columns** : 
* http://www.dofactory.com/sql/update

**Update multiple rows** : 
* https://stackoverflow.com/questions/11563869/update-multiple-rows-with-different-values-in-a-single-sql-query

* http://grammarofdev.blogspot.in/2013/11/sql-update-multiple-rows-with-single.html

ex.:
UPDATE `membership_list`
  SET `Country` = CASE `ID`
    WHEN '1' THEN 'Antarctica'
    WHEN '3' THEN 'Canada'
  END
WHERE `ID` IN (1,3);

**Insert multiple rows** : 
* https://stackoverflow.com/questions/2624713/how-do-i-insert-multiple-rows-without-repeating-the-insert-into-dbo-blah-part

**SQL Server Pivot** : 
* https://www.techonthenet.com/sql_server/pivot.php

**real-world-examples-of-3-table-joins-in-SQL** : 
* https://www.quora.com/What-are-some-real-world-examples-of-3-table-joins-in-SQL

**Cursor** :
* http://www.c-sharpcorner.com/UploadFile/63f5c2/cursor-in-sql-server/

**Window Function** :
* https://www.sqlshack.com/use-window-functions-sql-server/

**Triggers** : 
* https://www.c-sharpcorner.com/UploadFile/63f5c2/triggers-in-sql-server/

* https://www.c-sharpcorner.com/UploadFile/a53f1a/triggers-in-sql-server/

**Sql joins** : 
* https://www.c-sharpcorner.com/UploadFile/ff0d0f/joins-in-sql-server/

**SQL server** : 
* https://www.c-sharpcorner.com/technologies/sql-server

**SQL server- why select is called DML?** : 
* https://www.c-sharpcorner.com/blogs/why-select-is-called-dml

**Ways Of Finding Foreign Key In SQL Server** : 
* https://www.c-sharpcorner.com/blogs/how-can-i-list-foreign-key-in-sql-server

**SQL server query questions** : 
* https://www.c-sharpcorner.com/article/most-asked-sql-queries-in-interview-questions/

**Why cant i group by 1 when its ok to order by 1** : 
* https://stackoverflow.com/questions/3630949/why-cant-i-group-by-1-when-its-ok-to-order-by-1

* https://stackoverflow.com/questions/7392730/what-does-sql-clause-group-by-1-mean

**Dynamic SQL server ** : 
* https://www.codeproject.com/Articles/20815/Building-Dynamic-SQL-In-a-Stored-Procedure
