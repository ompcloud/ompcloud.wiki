Before offloading your application to the cloud, you need to instantiate a cluster relying on the Apache Spark framework. There is several ways to create a Spark cluster on each cloud provider. We present here a list non-exhaustive list of the solutions.

**Only Spark version 2.0+ is supported**

## Microsoft Azure

The easiest way is probably using HDInsight interface: See [Azure documentation](https://docs.microsoft.com/en-us/azure/hdinsight/hdinsight-apache-spark-jupyter-spark-sql).
To use it with OmpCloud, you need to [add your SSH key](https://docs.microsoft.com/en-us/azure/hdinsight/hdinsight-hadoop-linux-use-ssh-unix#a-idsshkeyaauthentication-ssh-keys) when configuring the cluster.

## Amazon Web Service

On AWS, a Spark cluster can be easily instantiate using [*cgcloud*](https://github.com/ompcloud/cgcloud).

## Local cluster

Another possibility is to setup Spark on your own computer cluster. In this case, you also need to setup an HDFS server.