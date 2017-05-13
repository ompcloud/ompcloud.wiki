The script used for the installation of OMPCloud uses the Debian package manager (`apt`, `apt-get`), so it only works for Debian-based linux distributions (Debian, Ubuntu, Linux Mint etc).

For other users, feel free to adapt the installation script to your system in order to download the necessary packages.

# Install from source

Inside the main directory of ompcloud run:

`make` for installing at the default directory (`/home/ubuntu/workspace`)

or

`make <ompcloud-install-dir>` for installing at a custom directory.

### Environment Variables

Assuming the following values:

```
<HADOOP_HOME> = <ompcloud-install-dir>/hadoop-2.7.3
<SPARK_HOME>  = <ompcloud-install-dir>/spark-2.1.0-bin-hadoop2.7
<LIBOMPTARGET_BUILD> = <ompcloud-install-dir>/libomptarget-build
```

Add the following lines to your `~/.<shell>rc` file (`<shell>` being bash, zsh etc):

```
export PATH="<HADOOP_HOME>/bin:<HADOOP_HOME>/sbin:<SPARK_HOME>/bin:$PATH"
export LIBRARY_PATH="<LIBOMPTARGET_BUILD>/lib:/usr/local/lib:$LIBRARY_PATH"
export LD_LIBRARY_PATH="<LIBOMPTARGET_BUILD>/lib:/usr/local/lib:$LD_LIBRARY_PATH"
```

# Install from release

Inside the main directory of the release of ompcloud run:

`make`

The installation will occur in the release directory.

### Environment Variables

Add the following lines to your `~/.<shell>rc` file (`<shell>` being bash, zsh etc):

```
export PATH="<ompcloud-release-dir>/bin:<ompcloud-release-dir>/sbin:<ompcloud-release-dir>/bin:$PATH"
export LIBRARY_PATH="<ompcloud-release-dir>/lib:/usr/local/lib:$LIBRARY_PATH"
export LD_LIBRARY_PATH="<ompcloud-release-dir>/lib:/usr/local/lib:$LD_LIBRARY_PATH"
```
