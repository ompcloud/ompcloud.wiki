Another way to try OmpCloud with minimal impact on your operating system is to download and use our Docker image in a container (but less flexible). After installing [Docker](https://docs.docker.com/engine/installation/), you can download, run and access a container on your machine using:

```
docker run --name ompcloud-test -d ompcloud/ompcloud-test:latest /sbin/my_init
docker exec -i -t ompcloud-test /bin/bash
```

Finally, our benchmark test can be executed by running the following scripts inside the container shell:

```
$OMPCLOUD_SCRIPT_DIR/ompcloud-quicktests.sh
```

Our test are run locally within the container using Spark and HDFS servers that was already setup. To see the file containing the current configuration of OmpCloud runtime, run the command:

```
cat $OMPCLOUD_CONF_PATH
```

In fact, the environment variable `$OMPCLOUD_CONF_PATH` defines the path of the configuration file to use when offloading the computation. This way, you can easily switch from one configuration to another by changing its value.

### Update to last git version

Our toolset is still very experimental, so it is probably a good idea to update it regularly. Update and recompilation within your container can be easily performed by running the following script:

```
$OMPCLOUD_SCRIPT_DIR/ompcloud-updatetools.sh
```

Another way is to update the docker image from the host using:

```
docker pull ompcloud/ompcloud-test:latest
```
