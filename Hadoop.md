#Hadoop ecosystem

##Pig
###設定schema

rawdata = LOAD '/user/maria_dev/123.csv' USING PigStorage(',') AS (exchange:chararray, symbol:chararray, date:chararray, open:float, high:float, low:float, close:float, volume:int, adj_close:float); 

### 查看schema
DESCRIBE rawdata;

### 設定新關係
rawdatalimit = LIMIT rawdata 100; 

DESCRIBE rawdatalimit;

###取要的欄位
getcolumns = FOREACH rawdatalimit GENERATE exchange, symbol, open; 

DESCRIBE getcolumns; 

###將資料存到HDFS檔案，沒有目錄是否會自動創建？自訂檔案名？
STORE getcolumns INTO '/user/maria_dev/123.csv' USING PigStorage(','); 

### 參考資料：
[hortonworks-hadoop-tutorial](http://hortonworks.com/hadoop-tutorial/how-to-use-basic-pig-commands/)

##Hive


##zookeeper