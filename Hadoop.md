# Hadoop ecosystem
## Basic

[Hadoop File System (FS) shell ](http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/FileSystemShell.html#ls)

example：

hadoop job -list

## Machine example：

4core 32G NameNode * 2

8core 32G DataNode * 3

## Pig

[Apache Pig 官方文件](http://pig.apache.org/docs/r0.16.0/start.html)

[Apache Pig 簡介](https://fenriswolf.me/2012/03/22/apache-pig-簡介/)

a. 要進到 Pig shell 裡請在 Linux shell 下輸入 pig

b. 要離開 Pig 的 grunt shell 請輸入 quit;

### 設定SCHEMA

`rawdata = LOAD '/user/maria_dev/123.csv' USING PigStorage(',') AS (exchange:chararray, symbol:chararray, date:chararray, open:float, high:float, low:float, close:float, volume:int, adj_close:float); `

### 查看SCHEMA
`DESCRIBE rawdata;`

### 設定新RELATIONS
`rawdatalimit = LIMIT rawdata 100; `

`DESCRIBE rawdatalimit;`

###取要的欄位
`getcolumns = FOREACH rawdatalimit GENERATE exchange, symbol, open; `

`DESCRIBE getcolumns; `

###將資料存到HDFS檔案，沒有目錄會自動創建，如下範例，會存在123.csv「資料夾」目錄底下，而非自訂檔案名，檔名為part-r-00000
`STORE getcolumns INTO '/user/maria_dev/123.csv' USING PigStorage(','); `

###Join兩個RELATIONS
`raw1 = LOAD '/user/maria_dev/123.csv' using PigStorage(',') AS (exchange:chararray, symbol:chararray, date:chararray, open:float, high:float, low:float, close:float, volume:int, adj_close:float);`

`raw4 = LOAD '/user/maria_dev/456.csv' using PigStorage(',') AS (exchange:chararray, symbol:chararray, date:chararray, open:float, high:float, low:float, close:float, volume:int, adj_close:float);`

`raw5 = JOIN raw1 BY (exchange), raw4 BY (close);`

`DESCRIBE raw5;`

### ORDER BY

### GROUP BY

### 參考資料：
[hortonworks-hadoop-tutorial](http://hortonworks.com/hadoop-tutorial/how-to-use-basic-pig-commands/)

[Pig’s Data Model](http://chimera.labs.oreilly.com/books/1234000001811/ch04.html)

# Pig Latin 與 SQL 對照表
## 1. Select
### 1.1 Select All
SQL：

`SELECT * FROM mytable;`

Pig：

`A = LOAD 'data' USING PigStorage(); `

`DUMP A;`

### 1.2 Select by columns
SQL：

`SELECT col1, col2 FROM mytable;`

Pig：

`A = LOAD 'data' USING PigStorage() AS (col1:int, col2:chararray, col3:float);`

`B = FOREACH A GENERATE col1, col2;`

`DUMP B;`

### 1.3 Set column alias

SQL：

`SELECT col1, col2 FROM mytable;`

Pig：

`A = LOAD 'data' USING PigStorage() AS (col1:int, col2:chararray, col3:float); `

`B = FOREACH A GENERATE col1, col2;`

`DUMP B;`

### 1.4 Type Casting

SQL：

`SELECT col1::INTEGER, col2::VARCHAR FROM mutable;`

Pig：

`A = LOAD 'data' USING PigStorage() AS (col1:int, col2:chararray, col3:float);`

`B = FOREACH A GENERATE (int)col1, (chararray)col2;`

`DUMP B;`

### 1.5 Limit

SQL：

`SELECT * FROM mytable LIMIT 10;`

Pig：

`A = LOAD 'data' USING PigStorage();`

`B = LIMIT A 10;`

`DUMP B;`

### 1.6 Order By

SQL：

`SELECT * FROM mytable ORDER BY col1 ASC;`

Pig：

`A = LOAD 'data' USING PigStorage() AS (col1:int, col2:chararray);`

`B = ORDER A BY col1 ASC;`

`DUMP B;`

### 1.7 Distinct

SQL：

`SELECT DISTINCT col1, col2 FROM mytable;`

Pig：

`A = LOAD 'data' USING PigStorage() AS (col1:int, col2:chararray, col3:float);`

`B = FOREACH A GENERATE col1, col2;`

`C = DISTINCT B;``

`DUMP C;`

## 2. Where
### 2.1 One Condition

SQL：

`SELECT * FROM mytable WHERE col1 > 20;`

Pig：

`A = LOAD 'data' USING PigStorage() AS (col1:int, col2:chararray);`

`B = FILTER A BY col1 > 20;`

`DUMP B;`

### 2.2 AND/OR

SQL：

`SELECT * FROM mytable WHERE col1 > 20 AND col2 == 'red';`

Pig：

`A = LOAD 'data' USING PigStorage() AS (col1:int, col2:chararray);`

`B = FILTER A BY (col1 > 20 AND col2 == 'red');`

`DUMP B;`

### 2.3 Like

SQL：

`SELECT * FROM mytable WHERE col1 like 'pig%';`

Pig：

`A = LOAD 'data' USING PigStorage() AS (col1:chararray);`

`B = FILTER A BY col1 matches 'pig.*';`

`DUMP B;`

## 3. Join
### 3.1 Inner Join

SQL：

`SELECT * FROM mytable INNER JOIN othertable ON mytable.col1 = othertable.col1;`

Pig：

`A = LOAD 'data1' USING PigStorage() AS (col1:int, col2:chararray);`

`B = LOAD 'data2' USING PigStorage() AS (col1:int, col2:chararray);`

`C = JOIN A BY col1, B BY col1;`

`DUMP C;`

### 3.2 Left Outer Join

SQL：

`SELECT * FROM mytable LEFT OUTER JOIN othertable ON mytable.col1 = othertable.col1;`

Pig：

`A = LOAD 'data1' USING PigStorage() AS (col1:int, col2:chararray);`

`B = LOAD 'data2' USING PigStorage() AS (col1:int, col2:chararray);`

`C = JOIN A by col1 LEFT OUTER, B BY col1;`

`DUMP C;`

### 3.3 Right Outer Join

SQL：

`SELECT * FROM mytable RIGHT OUTER JOIN othertable ON mytable.col1 = othertable.col1;`

Pig：

`A = LOAD 'data1' USING PigStorage() AS (col1:int, col2:char array);`

`B = LOAD 'data2' USING PigStorage() AS (col1:int, col2:char array);`

`C = JOIN A by col1 RIGHT OUTER, B BY col1;`

`DUMP C;`

### 3.4 Full Outer Join

SQL：

`SELECT * FROM mytable FULL OUTER JOIN othertable ON mytable.col1 = othertable.col1;`

Pig：

`A = LOAD 'data1' USING PigStorage() AS (col1:int, col2:chararray);`

`B = LOAD 'data2' USING PigStorage() AS (col1:int, col2:chararray);`

`C = JOIN A by col1 FULL OUTER, B BY col1;`

`DUMP C;`

### 3.5 Cross

SQL：

`SELECT * FROM mytable, othertable;`

Pig：

`A = LOAD 'data1' USING PigStorage() AS (col1:int, col2:chararray);`

`B = LOAD 'data2' USING PigStorage() AS (col1:int, col2:chararray);`

`C = CROSS A, B;`

`DUMP C;`

## 4. Group By
### 4.1 Count all records

SQL：

`SELECT COUNT(*) FROM mutable;`

Pig：

`A = LOAD 'data' USING PigStorage() AS (col1:int, col2:chararray, col3:float); `

`B = GROUP A ALL;`

`C = FOREACH B GENERATE COUNT(A);`

DUMP C;

### 4.2 Distinct Count

SQL：

`SELECT COUNT(DISTINCT col1) AS COUNT FROM mutable;`

Pig：

`A = LOAD 'data' USING PigStorage() AS (col1:int, col2:chararray, col3:float);`

`B = FOREACH A GENERATE col1;`

`C = DISTINCT B;`

`D = GROUP C BY col1;`

`E = FOREACH D GENERATE COUNT(C) AS count;`

`DUMP E;`

### 4.3 Distinct Count by Column

SQL：

`SELECT col1, COUNT(DISTINCT col2) AS COUNT FROM mytable GROUP BY col1;`

Pig：

`A = LOAD 'data' USING PigStorage() AS (col1:int, col2:chararray, col3:float); `

`B = GROUP A by col1;`

`C = FOREACH B {`

`D = DISTINCT A.col2;`

`GENERATE group as col1, COUNT(D) as count;}`

`DUMP C;`

### 5. Union

SQL：

`SELECT mycolumn FROM mytable1 UNION SELECT mycolumn FROM mytable2`

Pig

`A = LOAD 'data1' USING PigStorage() AS (col1:int);`

`B = LOAD 'data2' USING PigStorage() AS (col1:int);`

`C = UNION A, B;`

`DUMP C;`

### 5.1 Union all

SQL：

`SELECT * FROM mytable1 UNION SELECT * FROM mytable2`

Pig：

`A = LOAD 'data1' USING PigStorage() AS (col1:int, col2:chararray, col3:float);`

`B = LOAD 'data2' USING PigStorage() AS (col4:int, col5:chararray);`

`C = UNION A, B;`

`DUMP C;`
### 參考指令：

### 實用教學：
[Apache Pig中文教程合集](http://www.codelast.com/%E5%8E%9F%E5%88%9Bapache-pig%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B%E9%9B%86%E5%90%88/)

[自訂 Pig Eval Function – 基礎篇](https://fenriswolf.me/2012/03/26/自訂-pig-eval-function-基礎篇/) 

[自訂 Pig Eval Function – 型別檢查](https://fenriswolf.me/2012/04/01/自訂-pig-eval-function-型別檢查/)

## Hive

a. 要進到 Hive shell 裡請在 Linux shell 下輸入 hive

b. Hive 的指令最後都要加 ; 才會被視為完整的命令

c. 要離開 Hive shell 請輸入 quit;

## 其它
a. 指令最前端若為 $, 代表是要在 Linux shell 裡下此指令

b. 指令最前端若為 grunt>, 代表是要在 Pig 裡下此指令

c. 指令最前端若為 hive>, 代表是要在 Hive 裡下此指令

d. 指令最前端若為 psql>, 代表是要在 PostgreSQL 裡下此指令

e. 要在 Putty terminal 裡做複製,請按 ctrl + insert

f. 要在 Putty terminal 裡做貼上,請按滑鼠右鍵或按 shift + insert


### else：

sqoop連線=sql to hadoop

(關聯式資料庫)


## ZooKeeper

## getmerge files :
hadoop fs -getmerge gs://abc/* /root/abc