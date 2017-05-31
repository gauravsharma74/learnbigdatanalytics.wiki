* Resilient distributed dataset : Spark's primary data abstraction
* Scala and Python: Spark shells
* MapReduce has been helpful but is time consuming for most of the situations. Learning curve is longer to write MapReduce jobs as it takes specific programming skills and knowledge.
* Spark is fast, easy to use and is for general purpose. Speed comes from in memory computations.
* Spark runs on Hadoop clusters or Apache Mesos or even as standalone with its own scheduler
* Spark provides parallel distriuted processing, fault tolerance on commodity hardware, scalability etc.
* Analyze and model the data to obtain insights using adhoc analysis. Once insights are obtained production data processing application, a web app or some system to act upon those insights
* Spark parallelizes these apps across clusters while hiding the complexities of distributed systems programming and fault tolerance
* Engineers can use Spark to monitor, inspect and tune apps

![](https://cloud.githubusercontent.com/assets/28864160/26617361/6aa02e64-45f2-11e7-88cc-86b83ca4d0dd.png)

* Spark core is general purpose system providing scheduling, distributing and monitoring of the applications across the cluster

**Resilient Distributed Dataset**

* Distributed collection of elements that is parallelized across the cluster
* 2 types of RDD operations: Transformations and Actions
* Transformations are those that do not return a value. Nothing is evaluated during the definition of these transformation statements. Spark just creates these Direct Acyclic Graphs, DAG, which will only be evaluated at run time, named as lazy evaluation.
* Actions return value

![](https://cloud.githubusercontent.com/assets/28864160/26618840/71515470-45f9-11e7-9d5d-302599b265a5.png)

![](https://cloud.githubusercontent.com/assets/28864160/26619292/6c49fcb4-45fb-11e7-978b-e24fb48cd748.png)

* RDDs are immutable
* Three methods of creating RDD
1. parallelize an existing collection
2. referencing a dataset
3. transformation from an existing rdd
 
* dataset from any storage supported by hadoop: hdfs, cassandra, hbase, amazon s3
* types of files supported: text files, sequence files, hadoop inputformat


![](https://cloud.githubusercontent.com/assets/28864160/26622798/280353a8-4609-11e7-8ca6-5e89d5e10bc1.png)