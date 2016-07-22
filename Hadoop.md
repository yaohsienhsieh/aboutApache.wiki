#Hadoop ecosystem

##Pig
###設定schema

rawdata = LOAD '/user/maria_dev/123.csv' USING PigStorage(',') AS (exchange:chararray, symbol:chararray, date:chararray, open:float, high:float, low:float, close:float, volume:int, adj_close:float); 

### 查看schema
DESCRIBE rawdata;

### 設定新RELATIONS
rawdatalimit = LIMIT rawdata 100; 

DESCRIBE rawdatalimit;

###取要的欄位
getcolumns = FOREACH rawdatalimit GENERATE exchange, symbol, open; 

DESCRIBE getcolumns; 

###將資料存到HDFS檔案，沒有目錄會自動創建，如下範例，會存在123.csv「資料夾」目錄底下，而非自訂檔案名，檔名為part-r-00000
STORE getcolumns INTO '/user/maria_dev/123.csv' USING PigStorage(','); 

###Join兩個RELATIONS
raw1 = LOAD '/user/maria_dev/123.csv' using PigStorage(',') AS (exchange:chararray, symbol:chararray, date:chararray, open:float, high:float, low:float, close:float, volume:int, adj_close:float);

raw4 = LOAD '/user/maria_dev/456.csv' using PigStorage(',') AS (exchange:chararray, symbol:chararray, date:chararray, open:float, high:float, low:float, close:float, volume:int, adj_close:float);

raw5 = JOIN raw1 BY (exchange), raw4 BY (close);

DESCRIBE raw5;

### ORDER BY

### GROUP BY

### 參考資料：
[hortonworks-hadoop-tutorial](http://hortonworks.com/hadoop-tutorial/how-to-use-basic-pig-commands/)

[Pig’s Data Model](http://chimera.labs.oreilly.com/books/1234000001811/ch04.html)

#Pig Latin 與 SQL 對照表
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



##Hive


##zookeeper