We use [Apache Spark](https://spark.apache.org/) to run batch jobs and interactive exploration of large datasets.

The [discovery cluster](http://www.northeastern.edu/rc/) run by Research Computing uses IBM's Platform LSF and, soon, Slurm. This page documents setting up a standalone Spark cluster.

## Setting up a standalone Spark cluster

The first step is to add the current spark executable to your path. At the moment, we're using version 1.6.2:
```
$ export PATH=/home/dasmith/src/spark-1.6.2-bin-without-hadoop/bin:$PATH
```
For convenience, you should put this line (without the `$` shell prompt) in `.bashrc` in your home directory. Also, put the following lines in your `.bashrc`:
```
module load gnu-4.4-compilers
module load platform-mpi
module load gnu-4.8.1-compilers
module load fftw-3.3.3
module load oracle_java_1.8u60
module load hadoop-2.4.1
```

Then, request an interactive node for the spark master and driver programs:
```
$ bsub -n 2 -Is -q interactive-10g -R 'mem>96000' /bin/bash
```
You might choose to use other queues, such as `largemem-10g` or `ht-10g`, if `interactive-10g` is full.

Once you're logged into the interactive shell, run the following script to start the standalone spark cluster:
```
$ source saspark-c16.sh
```
Importantly, you should run this command in a directory (1) where you have write privileges and (2) that is accessible to all nodes on the cluster, such as your /gss_gpfs_scratch or /scratch directories. (Your /home directory appears to be a bad location, since NFS will suffer under the load.) This will allow all the worker processes on different machines to write their logs and scratch files to a common location, by default a random subdirectory called something like `tmp.XXXXX` in the current directory. After you stop the standalone cluster, as described below, you can remove this temporary directory.

If you run this script with `source' as above, your environment will now contain the additional variable
```
SPARK_SUBMIT_ARGS=--master spark://compute-0-001:7077 --driver-memory 80G --executor-memory 80G
```
which will be useful in invoking programs to connect to your cluster. The `--master` argument will be automatically set to whatever interactive machine you invoke it from.

You can run `bjobs` to see when your cluster nodes have started to run. For example
```
$ bjobs 
JOBID   USER    STAT  QUEUE      FROM_HOST   EXEC_HOST   JOB_NAME   SUBMIT_TIME
885018  dasmith RUN   interactiv discovery2  2*compute-0 /bin/bash  Aug  1 11:08
885033  dasmith RUN   ser-par-10 compute-0-0 16*compute- saspark[1] Aug  1 11:36
885033  dasmith RUN   ser-par-10 compute-0-0 16*compute- saspark[2] Aug  1 11:36
885033  dasmith RUN   ser-par-10 compute-0-0 16*compute- saspark[3] Aug  1 11:36
885033  dasmith RUN   ser-par-10 compute-0-0 16*compute- saspark[4] Aug  1 11:36
885033  dasmith RUN   ser-par-10 compute-0-0 16*compute- saspark[5] Aug  1 11:36
885033  dasmith RUN   ser-par-10 compute-0-0 16*compute- saspark[6] Aug  1 11:36
885033  dasmith RUN   ser-par-10 compute-0-0 16*compute- saspark[7] Aug  1 11:36
885033  dasmith RUN   ser-par-10 compute-0-0 16*compute- saspark[8] Aug  1 11:36
885033  dasmith RUN   ser-par-10 compute-0-0 16*compute- saspark[9] Aug  1 11:36
885033  dasmith PEND  ser-par-10 compute-0-0             *spark[10] Aug  1 11:36
885033  dasmith PEND  ser-par-10 compute-0-0             *spark[11] Aug  1 11:36
885033  dasmith PEND  ser-par-10 compute-0-0             *spark[12] Aug  1 11:36
885033  dasmith PEND  ser-par-10 compute-0-0             *spark[13] Aug  1 11:36
885033  dasmith PEND  ser-par-10 compute-0-0             *spark[14] Aug  1 11:36
885033  dasmith PEND  ser-par-10 compute-0-0             *spark[15] Aug  1 11:36
885033  dasmith PEND  ser-par-10 compute-0-0             *spark[16] Aug  1 11:36
885033  dasmith PEND  ser-par-10 compute-0-0             *spark[17] Aug  1 11:36
885033  dasmith PEND  ser-par-10 compute-0-0             *spark[18] Aug  1 11:36
885033  dasmith PEND  ser-par-10 compute-0-0             *spark[19] Aug  1 11:36
885033  dasmith PEND  ser-par-10 compute-0-0             *spark[20] Aug  1 11:36
```
This shows that nine works out of 20 have acquired the resources to run. Others will start as slots become available. By default, there are running on the `ser-par-10g` queue, which limits jobs to 24 hours.

## Submitting jobs to the Spark cluster

Once at least some workers are running&mdash;you don't need to wait for them all&mdash;you can submit jobs. For example, you could start up an interactive spark scala shell
```
$ spark-shell $SPARK_SUBMIT_ARGS
```
or python shell
```
$ pyspark $SPARK_SUBMIT_ARGS
```
(I should add something about R sessions here, as well.)

For batch jobs, you'll use `spark-submit`, or some other script that wraps it. (For utility scripts such as `passim`, `vtrun`, or `pretty-cluster.sh`, see other documentation on this site.) In general, you can submit JVM classes, compiled from scala or java, like so:
```
$ spark-submit $SPARK_SUBMIT_ARGS --class vtpassim.MetsAlto SRC_PATH/target/scala-2.10/vtpassim_2.10-0.1.0.jar other arguments
```

To submit python scripts, you would run something like:
```
$ spark-submit $SPARK_SUBMIT_ARGS script.py other arguments
```

## Shutting down your Spark cluster

At present, you need to kill the master and the workers separately. Use the LSF `bkill` command to kill the worker jobs. For instance, in the `bjobs` listing above, the workers all shared job number 885033 in the first column. All you need to do is run `bkill 885033`.

To kill the master, if you are still logged into the original interactive shell, you can run `jobs` to see local background jobs. For example:
```
$ jobs
[1]+  Running                 "$sbin"/run-master.sh &
```
Simply run `kill %1` to kill it. If you've already logged out of the interactive shell, use `bkill` to kill the remaining process if necessary.

Finally, you can remove the temporary `tmp.XXXXX` directory, located in the directory where you started the spark cluster, unless you want to refer to it for debugging.
