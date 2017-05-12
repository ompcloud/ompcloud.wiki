## Describe you application using the OpenMP accelerator model

TBD

## Compile your own application

To use our cloud offloading workflow for your own program, you can compile your code by running something like:

```
clang -fopenmp -omptargets=x86_64-unknown-linux-spark myapp.c
```

Our toolset relies on our custom version of LLVM and Clang that are available [here](https://github.com/ompcloud). 

## Instantiate a cluster

If you want to run an application on AWS, you need to setup your cluster. The cluster can be easily instantiate using [*cgcloud*](https://github.com/ompcloud/cgcloud), the  command is directly available in the container. 

## Configuration of the OmpCloud runtime

You need to configure the credential to allow your application to offload computation to the newly created cluster. The environment variable `$OMPCLOUD_CONF_PATH` defines the path of the configuration file to use when offloading the computation. This way, you can easily switch from one configuration to another by changing its value.

```
cat $OMPCLOUD_CONF_PATH
```
You can find some examples of the configuration file [here](https://github.com/ompcloud/ompcloud/tree/master/conf).