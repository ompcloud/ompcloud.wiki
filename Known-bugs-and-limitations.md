## Location of OMP Device clause

Compilation of the program fails if the OMP Device clause is defined alone before the offloading region.

## Running out of the binary path

When offloading computation to the cloud device, Libomptarget libary transmits the JAR file to the Spark driver node. If you run the executable outside of its own path, libomptarget is not able to find the JAR file.

## Slow reading from HDFS server

There is a bug with the version of libhdfs3 used that makes the reading from HDFS server very slow in some case.
