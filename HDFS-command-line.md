**hdfs dfs <command>**

e.g. hdfs dfs -ls , this shows current directory

**scheme://authority/path**

scheme for hdfs is hdfs
scheme for local filesystem is file

e.g. coply from local to hdfs
hdfs dfs -cp 
file://sampledata/spark/myfile.txt
hdfs://rvm.ibm.com:8020/user/spark/myfile.txt

scheme and authority are optional. defualts can be taken from core-site.xml



