# solr基本：

[Solr官方網站](http://lucene.apache.org/solr/)

Solr indexes are called cores

http://104.155.194.226:8983/solr/banana/src/index.html#/dashboard

# solr指令：

bin/solr start -e cloud -noprompt

bin/solr stop -all ; rm -Rf example/cloud/

bin/post -c userlog /mnt/solr/data/year=2016/month=06/day=01/

solr start with max heap:

bin/solr start -m 6g

丟資料到solr的指令

solr/bin/post -c userlog -type application/json /logfile 

如果是目錄就加個/*

# solr設定：

solr core需要四個檔案：e.g. solr.xml

# 視覺化 Banana

[Banana](https://github.com/lucidworks/banana)

# 解決問題：
找不重複id可以使用SimpleFacetParameters

solrperformanceproblem