下過的指令：

`create table dfs.tmp.uidpidcount_0425 as select columns[2] as UID, columns[8] as PID, count(*) as _COUNT from dfs.`/mnt/day=25` where columns[8] <> '0' and LENGTH(columns[8]) < 6 group by columns[2], columns[8] order by columns[2], columns[8];`

`select count(*) from dfs.`/Users/martinhsieh/Documents/abc/`;`

`cat test|~/Drill/apache-drill-1.6.0/bin/drill-embedded;`

`create table dfs.tmp.test1 as select columns[2] as UID, columns[8] as PID, count(8) as _COUNT from dfs.`/Users/martinhsieh/Documents/abc/` where columns[8] <> '0' and LENGTH(columns[8]) < 6 group by columns[2], columns[8] order by columns[2], columns[8];`

`select columns[2] as UID, columns[8] as PID, count(8) as _COUNT from dfs.`/Users/martinhsieh/Documents/abc/` where columns[8] <> '0' and LENGTH(columns[8]) < 6 group by columns[2], columns[8] order by columns[2], columns[8];`

`select columns[2] as UID, columns[8] as PID, count(*) as _COUNT from dfs.`/Users/martinhsieh/Documents/abc/` where columns[8] <> '0' and LENGTH(columns[8]) < 6 group by columns[2], columns[8] order by columns[2], columns[8];`

`create table dfs.tmp.uidpidcount_0425 as select columns[2] as UID, columns[8] as PID, count(*) as _COUNT from dfs.`/Users/martinhsieh/Documents/abc/` where columns[8] <> '0' and LENGTH(columns[8]) < 6 group by columns[2], columns[8] order by columns[2], columns[8];`



