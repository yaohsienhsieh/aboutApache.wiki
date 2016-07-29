# Note

github會把｀｀吃掉，要記得補上路徑的｀｀

### SQL指令：
`bin/drill-embedded`  
啟動Drill單點版

`alter session set `planner.enable_decimal_data_type`=true;`  
打開decimal的預設

`alter session set `store.format`='cvs';`  
存成cvs檔

###設定Drill：
`drill.exec: { 
cluster-id: "drillbits1", 
zk.connect: "localhost:2181" 
}`  
設定drill跟zookeeper

`http://127.0.0.1:8047`  
Drill 預設Web

### zookeeper
`sudo bin/zkServer.sh start`

`sudo bin/zkServer.sh stop`

`./zkServer.sh status`

`tickTime=2000`

`dataDir=/var/zookeeper`

`clientPort=2181`

`select * from sys.drillbits;`

驗證所有dirll是否都已經被加入到集群

### 下過的指令：
`create table dfs.tmp.uidpidcount_0425 as select columns[2] as UID, columns[8] as PID, count(*) as _COUNT from dfs.`/mnt/day=25` where columns[8] <> '0' and LENGTH(columns[8]) < 6 group by columns[2], columns[8] order by columns[2], columns[8];`

`select count(*) from dfs.`/Users/martinhsieh/Documents/abc/`;`

`cat test|~/Drill/apache-drill-1.6.0/bin/drill-embedded;`

`create table dfs.tmp.test1 as select columns[2] as UID, columns[8] as PID, count(8) as _COUNT from dfs.`/Users/martinhsieh/Documents/abc/` where columns[8] <> '0' and LENGTH(columns[8]) < 6 group by columns[2], columns[8] order by columns[2], columns[8];`

`select columns[2] as UID, columns[8] as PID, count(8) as _COUNT from dfs.`/Users/martinhsieh/Documents/abc/` where columns[8] <> '0' and LENGTH(columns[8]) < 6 group by columns[2], columns[8] order by columns[2], columns[8];`

`select columns[2] as UID, columns[8] as PID, count(*) as _COUNT from dfs.`/Users/martinhsieh/Documents/abc/` where columns[8] <> '0' and LENGTH(columns[8]) < 6 group by columns[2], columns[8] order by columns[2], columns[8];`

`create table dfs.tmp.uidpidcount_0425 as select columns[2] as UID, columns[8] as PID, count(*) as _COUNT from dfs.`/Users/123/456/abc/` where columns[8] <> '0' and LENGTH(columns[8]) < 6 group by columns[2], columns[8] order by columns[2], columns[8];`

## Support Pig：

Count How Many

`select count(columns[0]) from dfs.`/mnt/123/456/789/pigtest.csv/` WHERE columns[5] = '2015' AND columns[6] = '9';`

Individual View_ID

`select distinct count(columns[4]) from dfs.`/mnt/drill/data/aspig/pigtest.csv/` WHERE columns[5] = '2015' AND columns[6] = '9';`

`select distinct COUNT(columns[4]) from dfs.`/mnt/drill/data/aspig/warroom_data.csv/` WHERE columns[5] = '2016' AND columns[6] = '7';`

`select distinct COUNT(columns[4]) from dfs.`/mnt/drill/data/aspig/warroom_data.csv/` WHERE columns[5] = '2015';`  select distinct COUNT不符合語法規則，切記！

` select distinct COUNT(columns[4]) from dfs.`/mnt/drill/data/aspig/pigtest.csv/` WHERE columns[5] = '2015' AND columns[6] = '9' AND columns[7] = 29  UNION select distinct COUNT(columns[5]) from dfs.`/mnt/drill/data/aspig/pigtest.csv/` WHERE columns[5] = '2015' AND columns[6] = '9' AND columns[7] = 29;`
  select distinct COUNT不符合語法規則，切記！

正解，記得補上｀｀：

`SELECT COUNT(DISTINCT columns[4]) from dfs.`/mnt/drill/data/aspig/warroom_data.csv/` WHERE columns[5] = '2016' AND columns[6] = '7';`




`#!/bin/env bash`

`VARIABLE="testvalue"`

`SQL="SELECT '${VARIABLE}' from sys.version;"`

`sqlline -u jdbc:drill: -n cmatta -p xxxx <<< $SQL`

### 試過的辦法：
1.current time can’t not be index

2.can’t find

`ALTER SESSION SET TIME_ZONE = '-5:0';`

`ALTER SESSION SET NLS_DATE_FORMAT = 'DD-MON-YYYY HH24:MI:SS';`

`SELECT SESSIONTIMEZONE, CURRENT_TIMESTAMP FROM DUAL;`

3.can’t use Declare

4.cant’ get date

`https://www.google.com.tw/url?sa=t&rct=j&q=&esrc=s&source=web&cd=8&cad=rja&uact=8&ved=0ahUKEwjlhZ_m-a3NAhVFEpQKHeaWDA0QFghXMAc&url=http%3A%2F%2Fwww.w3schools.com%2Fsql%2Ffunc_getdate.asp&usg=AFQjCNH_nsb3itZir-fcnASH6bBcsvbYSQ`

### 試著解決Drill爆炸結果沒有效果的指令
`alter session set `exec.queue.timeout_millis`=9223372036854775807`

`alter session set `exec.queue.timeout_millis`=1;`

`alter session set `exec.schedule.assignment.old`=true`

`alter session set `exec.queue.small`=900;`

`alter session set `exec.queue.large`=1000;`

`alter session set `exec.min_hash_table_size`=073741824;`

`alter session set `exec.errors.verbose`=true;`

`alter session set `planner.broadcast_threshold`=2147483647;`

`!set timeout 0`

`!set verbose true`

`!set outputFormat csv`

`DRILL_MAX_DIRECT_MEMORY="16G"`

`DRILL_HEAP="8G"`