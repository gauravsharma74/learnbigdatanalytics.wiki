* **Node > Rack > Cluster**
* 1 rack consists of 30-40 nodes, that are connected to the same switch
* Network bandwidth between any two nodes in the same rack is greater than bandwidth between two nodes on different racks
* **HDFS** runs on top of the existing file system and is not [POSIX](https://github.com/gauravsharma74/learnbigdatanalytics/wiki/POSIX) compliant
* It is designed to tolerate high component failure rate by replication of data
* **Seeks** are generally expensive operations that are useful when they only need to analyze a small subset of your dataset. Since Hadoop is designed to run over your entire dataset, it is best to minimize seeks by using large files. Hadoop is designed for streaming or sequential data access rather than random access. Sequential data access means fewer seeks, since Hadoop only seeks to the beginning of each block and begins reading sequentially from there. Hadoop uses blocks to store a file or parts of a file.
* A HADOOP block is a file under the underlying file system. Default is 64MB. Most of the blocks run with 128 MB or larger.
* Blocks are fixed in size so it is easy to estimate how many blocks can fit on a disk
* Each block is replicated on multiple nodes
* 2 types of nodes: NameNode and DataNode. 
* NameNode stored metadata of all datanodes. NameNode should have as much RAM as possible as it stores entire filesystem metadata in the memory
* DataNode stores blocks
* JobTracker manages MapReduce v1 jobs. There is only one of these on the cluster. It schedules the map tasks and reduce tasks on the appropriate task tracker
* To achieve parallelism for your map and reduce tasks, there are many task trackers in a hadoop cluster

* Each TaskTracker spawns JVM to run your map and reduce tasks. It communicates with the job tracker and reads blocks from DataNodes

![](https://cloud.githubusercontent.com/assets/28864160/26568237/61141000-451f-11e7-837a-d531c56f4b3c.png)

**Hadoop 2.2 architecture**

* Each new framework will have its own resource manager and scheduler. Thats how YARN got originated. Yet Another Resource Negotiator. YARN is for generic scheduling and resource management. This way Hadoop can support more than MapReduce.

* There are no task trackers and job tracker

![](https://cloud.githubusercontent.com/assets/28864160/26568886/8a80e04e-4524-11e7-8855-680066217d65.png)
![](https://cloud.githubusercontent.com/assets/28864160/26568945/e24118c6-4524-11e7-9f33-113c44a5698c.png)
![](https://cloud.githubusercontent.com/assets/28864160/26568976/29489c08-4525-11e7-9bfc-19ee2dbc1336.png)
![](https://cloud.githubusercontent.com/assets/28864160/26569015/8a1e2e4e-4525-11e7-9f24-0f623be922a2.png)
![](https://cloud.githubusercontent.com/assets/28864160/26569281/3ab7a2c0-4527-11e7-896d-aeaf8e5c4c40.png)