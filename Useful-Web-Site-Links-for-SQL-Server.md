# SQL Server 

**Indexes** :
* https://www.mssqltips.com/sqlservertip/1206/understanding-sql-server-indexing/

* https://www.codeproject.com/Articles/837192/B-tree-Indexes

* https://www.sqlpassion.at/archive/2015/06/29/primary-key-vs-clustered-index/

* https://docs.microsoft.com/en-us/sql/relational-databases/indexes/clustered-and-nonclustered-indexes-described?view=sql-server-2017 

* https://www.c-sharpcorner.com/uploadfile/nipuntomar/clustered-index-and-non-clustered-index-in-sql-server/

* https://www.codeproject.com/Articles/190263/Indexes-in-MS-SQL-Server

  1. **Spatial index in SQL Server** : 
     * https://docs.microsoft.com/en-us/sql/relational-databases/spatial/spatial-indexes-overview?view=sql-server-2017

  2. **Unique index in SQL Server** : 
     * https://docs.microsoft.com/en-us/sql/relational-databases/indexes/create-unique-indexes?view=sql-server-2017

  3. **Filtered index in SQL Server** : 
     * https://docs.microsoft.com/en-us/sql/relational-databases/indexes/create-filtered-indexes?view=sql-server-2017

  4. **XML index in SQL Server** : 
     * https://docs.microsoft.com/en-us/sql/relational-databases/xml/xml-indexes-sql-server?view=sql-server-2017

  5. **FullText index in SQL Server** : 
     * https://docs.microsoft.com/en-us/sql/t-sql/statements/create-fulltext-index-transact-sql?view=sql-server-2017

  6. **Indexes with Included Columns in SQL Server** : 
     * https://docs.microsoft.com/en-us/sql/relational-databases/indexes/create-indexes-with-included-columns?view=sql-server-2017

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

* https://www.c-sharpcorner.com/UploadFile/0c1bb2/insertselectupdate-delete-records-in-single-stored-proce/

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

* https://stackoverflow.com/questions/15931607/convert-rows-to-columns-using-pivot-in-sql-server

* https://docs.microsoft.com/en-us/sql/t-sql/queries/from-using-pivot-and-unpivot?view=sql-server-2017

* http://sqlhints.com/2014/03/18/dynamic-pivot-in-sql-server/

* http://www.sqlrelease.com/dynamic-pivot-query-in-sql-server

* https://www.tutorialgateway.org/pivot-sql/

**Unpivot** : 
* https://www.tutorialgateway.org/unpivot-in-sql/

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

* https://www.tutorialgateway.org/sql/

**SQL server- why select is called DML?** : 
* https://www.c-sharpcorner.com/blogs/why-select-is-called-dml

**Ways Of Finding Foreign Key In SQL Server** : 
* https://www.c-sharpcorner.com/blogs/how-can-i-list-foreign-key-in-sql-server

**SQL server query questions** : 
* https://www.c-sharpcorner.com/article/most-asked-sql-queries-in-interview-questions/

**Why cant i group by 1 when its ok to order by 1** : 
* https://stackoverflow.com/questions/3630949/why-cant-i-group-by-1-when-its-ok-to-order-by-1

* https://stackoverflow.com/questions/7392730/what-does-sql-clause-group-by-1-mean

**Dynamic SQL server** : 
* https://www.codeproject.com/Articles/20815/Building-Dynamic-SQL-In-a-Stored-Procedure

**Split in SQL Server** : 
* https://blog.sqlauthority.com/2018/05/04/sql-server-split-comma-separated-value-string-in-a-column-using-string_split/

**Shortcut key for SQL Server** : 
* https://docs.microsoft.com/en-us/sql/ssms/sql-server-management-studio-keyboard-shortcuts?view=sql-server-2017

**Lag & Lead in SQL Server** : 
* https://blog.sqlauthority.com/2011/11/15/sql-server-introduction-to-lead-and-lag-analytic-functions-introduced-in-

**RDBMS vs No-Sql** : 
* https://www.loginradius.com/engineering/relational-database-management-system-rdbms-vs-nosql/

**RDBMS vs No-Sql vs Columnar DB** : 
* http://www.rosebt.com/blog/row-vs-columnar-vs-nosql-databases
* https://www.dbbest.com/blog/nosql-vs-row-vs-column/

**Pages and Extents in SQL Server** :
* https://docs.microsoft.com/en-us/sql/relational-databases/pages-and-extents-architecture-guide?view=sql-server-2017

**Heaps in SQL Server** :
* https://docs.microsoft.com/en-us/sql/relational-databases/indexes/heaps-tables-without-clustered-indexes?view=sql-server-2017

**Fill factor in SQL Server** : 
* https://www.codeproject.com/Tips/830192/Fill-factor-in-SQL-server

**DMV in SQL Server** :
* https://www.codeproject.com/Articles/16861/Dynamic-Management-Views-DMV-A-SQL-Server-Fea

* https://docs.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/system-dynamic-management-views?view=sql-server-2017

**Pages in SQL Server** : 
https://stackoverflow.com/questions/4657648/what-is-a-page-in-sql-server-and-do-i-need-to-worry

**Execution sequence in SQL Server** : 
* https://stackoverflow.com/questions/1130062/what-is-the-execution-sequence-of-group-by-having-and-where-clause-in-sql-serve

* https://docs.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql?view=sql-server-2017#logical-processing-order-of-the-select-statement

**Indexed views** : 
* https://www.codeproject.com/Articles/199058/SQL-Server-Indexed-Views-Speed-Up-Your-Select-Quer

* https://docs.microsoft.com/en-us/sql/relational-databases/views/create-indexed-views?view=sql-server-2017

**Materialized View** : 
* https://docs.microsoft.com/en-us/azure/architecture/patterns/materialized-view

* http://aboutsqlserver.com/2011/03/24/indexed-materialized-views-in-microsoft-sql-server/


**SQL Server Execution Plan** : 
* https://www.c-sharpcorner.com/article/sql-server-execution-plans/

* https://www.red-gate.com/simple-talk/sql/performance/graphical-execution-plans-for-simple-sql-queries/

**Logical joins vs Physical joins** : 
* https://sqlwithmanoj.com/2010/10/06/physical-join-vs-logical-join/

**Joins in SQL Server** : 

1. **Logical joins** :
* https://blogs.msdn.microsoft.com/craigfr/2006/07/19/introduction-to-joins/

2. **Physical joins** : 
    1. **Nested loop join** :
     * https://blogs.msdn.microsoft.com/craigfr/2006/07/26/nested-loops-join/

    2. **Merge join** : 
     * https://blogs.msdn.microsoft.com/craigfr/2006/08/03/merge-join/

    3. **Hash join** : 
     * https://blogs.msdn.microsoft.com/craigfr/2006/08/10/hash-join/

     * https://sqlity.net/en/1490/a-join-a-day-the-hash-join/



**Nested loop,Merge and Hash join** :
* http://www.madeiradata.com/loop-hash-and-merge-join-types/

* http://www.sqlserverblogforum.com/2011/10/merge-join-vs-hash-join-vs-nested-loop-join/

* http://www.sqlrelease.com/nested-loop-merge-and-hash-joins-in-sql-server

**Insert multiple records** : 
* https://blog.sqlauthority.com/2007/06/08/sql-server-insert-multiple-records-using-one-insert-statement-use-of-union-all/

**View in SQL Server** : 
* https://www.c-sharpcorner.com/UploadFile/63f5c2/view-in-sql-server/

**Covering Index** : 
* https://www.c-sharpcorner.com/UploadFile/b075e6/improving-sql-performance-using-covering-indexes/

* https://www.red-gate.com/simple-talk/sql/learn-sql-server/using-covering-indexes-to-improve-query-performance/

**Scenario based Questions and queries** : 
* http://www.sqlscientist.com/2014/03/sql-server-interview-questions.html

* https://www.c-sharpcorner.com/blogs/a-scenario-based-sql-interview-queries-test-modeltraining

**Complex queries** : 
* http://www.bullraider.com/database/sql-tutorial/7-complex-queries-in-sql

* https://www.c-sharpcorner.com/article/50-important-queries-in-sql-server/

**Sql server arithmetic operators** : 
* https://www.tutorialgateway.org/sql-arithmetic-operators/

**Try-Catch** : 
* https://www.tutorialgateway.org/sql-try-catch/




