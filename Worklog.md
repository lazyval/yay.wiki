### 19 March

Ok, so it's not a secret that Hadoop uses Thrift and it's RPC system for it's internals, what is secret though is how to use it: there is a shortage of good documentation on the matter, it's basically guys from [Spotify that worked on their python client back in 2012](https://snakebite.readthedocs.io/en/latest/hadoop_rpc.html) and [Hadoop wiki instance which was last updated in 2013](https://wiki.apache.org/hadoop/HadoopRpc). 

### 17 April

Whoa, it seems like internally Hadoop uses whole bunch of ways to communicate between services: 

> Internally, Hadoop mostly uses Hadoop IPC to communicate amongst servers. (Part of the goal of the Apache Avro project is to replace Hadoop IPC with something that is easier to evolve and more language-agnostic; HADOOP-6170 is the relevant ticket.) Hadoop also uses HTTP (for the secondarynamenode communicating with the namenode and for the tasktrackers serving map outputs to the reducers) and a raw network socket protocol (for datanodes copying around data).

The good news though, is that it's [quite easy to setup a test cluster](https://hub.docker.com/r/sequenceiq/hadoop-docker/) via docker to play with it. Also it seems like all the docs on the internet focus on hadoop hrpc v7, meanwhile guys from Hadoop moved on to v9, which drops support for alternative payload serializers (and focuses on protobuf). Up-to-date protocol can be reverse-engineered from [java sources](https://github.com/apache/hadoop/blob/trunk/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/ipc/Client.java), but it seems it's still reliant on protobuf.