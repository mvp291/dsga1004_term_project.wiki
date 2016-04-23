# DSGA1004 - Big Data Project
This wiki will be used to document some technical details relevant to the project.
## Using HPC to run Hadoop streaming jobs
We will need to use the MapReduce programming model to perform some data processing tasks.
For that purpose we will use a Hadoop Streamming Job and Python scripts in the Dumbo Hadoop Cluster.
### Run the MapReduce job
To run the MapReduce job:

    export HADOOP_HOME=/opt/cloudera/parcels/CDH-5.4.5-1.cdh5.4.5.p0.7/lib
    hadoop jar $HADOOP_HOME/hadoop-mapreduce/hadoop-streaming.jar -numReduceTasks 2 -file $HOME/example/hadoop-streaming/src \
    -mapper src/mapper.sh -reducer src/reducer.sh -input book.txt -output example.out

For further information on Dubo Cluster:
https://wikis.nyu.edu/display/NYUHPC/Clusters+-+Dumbo

MapReduce tutorial:
https://wikis.nyu.edu/display/NYUHPC/Big+Data+Tutorial+1%3A+MapReduce
### Getting results back from outside campus
Create a ssh tunnel from localhost to hpc (host1) and then dumbo (host2) only accessible through hpc:

    ssh -L <port_number>:host2:22 -N host1

Then use this tunnel to get results using scp:

    scp -P <port_number> <user>@127.0.0.1:/path/to/file .