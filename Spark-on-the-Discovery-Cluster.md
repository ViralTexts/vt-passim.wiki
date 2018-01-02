We use [Apache Spark](https://spark.apache.org/) to run batch jobs and interactive exploration of large datasets.

The [discovery cluster](http://www.northeastern.edu/rc/) run by Research Computing uses [Slurm](http://slurm.schedmd.com/). This page documents setting up a standalone Spark cluster.

## Setting up a standalone Spark cluster

The first step is to add the current spark executable to your path. I've created an alias to track the current stable version:
```
$ export PATH=/home/dasmith/src/spark/bin:$PATH
```
For convenience, you should put this line (without the `$` shell prompt) in `.bashrc` in your home directory. Also, put the following lines in your `.bashrc` to load required dependencies:
```
module load gnu-4.4-compilers
module load platform-mpi
module load gnu-4.8.1-compilers
module load fftw-3.3.3
module load oracle_java_1.8u60
module load hadoop-2.4.1
module load slurm-14.11.8
```

Then, start up a cluster of spark workers and a master node with:
```
$ source run-saspark.sh
```

By default, this uses the `ser-par-10g` queue. If that queue is full, you might use, e.g., `ser-par-10g-4` with the `QUEUE` environment variable:
```
$ QUEUE=ser-par-10g-4 source run-saspark.sh
```

This command will create a temporary directory in `/gss_gpfs_scratch/<username>/tmp` for the spark workers to communicate.  You can delete it after the cluster is stopped.

Your environment will now contain the additional variable
```
SPARK_SUBMIT_ARGS=--master spark://compute-0-001:7077 --driver-memory 80G --executor-memory 40G --executor-cores 5
```
which will be useful in invoking programs to connect to your cluster.

You can run `squeue` to see how many of your cluster nodes have started to run. For example
```
$ squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
        10304890_1 ser-par-1 saspark-  dasmith  R    1:34:12      1 compute-0-200
        10304890_2 ser-par-1 saspark-  dasmith  R    1:34:12      1 compute-0-200
        10304890_3 ser-par-1 saspark-  dasmith  R    1:34:12      1 compute-0-234
        10304890_4 ser-par-1 saspark-  dasmith  R    1:34:12      1 compute-0-234
        10304890_5 ser-par-1 saspark-  dasmith  R    1:34:12      1 compute-0-234
        10304890_6 ser-par-1 saspark-  dasmith  R    1:34:12      1 compute-0-224
        10304890_7 ser-par-1 saspark-  dasmith  R    1:34:12      1 compute-0-224
        10304890_8 ser-par-1 saspark-  dasmith  R    1:34:12      1 compute-0-224
        10304890_9 ser-par-1 saspark-  dasmith  R    1:34:12      1 compute-0-225
       10304890_10 ser-par-1 saspark-  dasmith  R    1:34:12      1 compute-0-225
       10304890_11 ser-par-1 saspark-  dasmith  R    1:34:12      1 compute-0-225
       10304890_12 ser-par-1 saspark-  dasmith  R    1:34:12      1 compute-0-301
       10304890_13 ser-par-1 saspark-  dasmith  R    1:34:12      1 compute-0-301
       10304890_14 ser-par-1 saspark-  dasmith  R    1:34:12      1 compute-0-301
       10304890_15 ser-par-1 saspark-  dasmith  R    1:34:12      1 compute-0-302
       10304890_16 ser-par-1 saspark-  dasmith  R    1:34:12      1 compute-0-302
       10304890_17 ser-par-1 saspark-  dasmith  R    1:34:12      1 compute-0-302
          10304887 ser-par-1 saspark-  dasmith  R    1:34:41      1 compute-0-217
       10304890_21 ser-par-1 saspark-  dasmith  R    1:32:00      1 compute-0-202
       10304890_22 ser-par-1 saspark-  dasmith  R    1:32:00      1 compute-0-202
       10304890_23 ser-par-1 saspark-  dasmith  R    1:32:00      1 compute-0-202
       10304890_18 ser-par-1 saspark-  dasmith  R    1:32:59      1 compute-0-150
       10304890_19 ser-par-1 saspark-  dasmith  R    1:32:59      1 compute-0-150
       10304890_20 ser-par-1 saspark-  dasmith  R    1:32:59      1 compute-0-150
       10304890_24 ser-par-1 saspark-  dasmith  R    1:19:31      1 compute-0-205
       10304890_25 ser-par-1 saspark-  dasmith  R    1:19:31      1 compute-0-205
       10304890_26 ser-par-1 saspark-  dasmith  R    1:19:31      1 compute-0-205
       10304890_27 ser-par-1 saspark-  dasmith  R    1:12:19      1 compute-0-245
       10304890_28 ser-par-1 saspark-  dasmith  R    1:12:19      1 compute-0-245
       10304890_29 ser-par-1 saspark-  dasmith  R    1:12:19      1 compute-0-245
       10304890_33 ser-par-1 saspark-  dasmith  R    1:04:47      1 compute-0-172
       10304890_34 ser-par-1 saspark-  dasmith  R    1:04:47      1 compute-0-172
       10304890_35 ser-par-1 saspark-  dasmith  R    1:04:47      1 compute-0-172
       10304890_30 ser-par-1 saspark-  dasmith  R    1:05:39      1 compute-0-216
       10304890_31 ser-par-1 saspark-  dasmith  R    1:05:39      1 compute-0-216
       10304890_32 ser-par-1 saspark-  dasmith  R    1:05:39      1 compute-0-216
       10304890_39 ser-par-1 saspark-  dasmith  R      54:24      1 compute-0-182
       10304890_40 ser-par-1 saspark-  dasmith  R      54:24      1 compute-0-182
       10304890_36 ser-par-1 saspark-  dasmith  R      55:48      1 compute-0-167
       10304890_37 ser-par-1 saspark-  dasmith  R      55:48      1 compute-0-167
       10304890_38 ser-par-1 saspark-  dasmith  R      55:48      1 compute-0-167
```
Note the lone job (here, 10304887) for the master node and the array job (here, 10304890) for the workers.  By default, workers run on the `ser-par-10g` queue, which limits jobs to 24 hours.

## Submitting jobs to the Spark cluster

Once at least some workers are running&mdash;you don't need to wait for them all&mdash;you can submit jobs.  For example, you could start up an interactive spark scala shell
```
$ srun --pty spark-shell $SPARK_SUBMIT_ARGS
```
or python shell
```
$ srun --pty pyspark $SPARK_SUBMIT_ARGS
```
or R shell
```
$ srun --pty sparkR $SPARK_SUBMIT_ARGS
```

I've prefixed these commands with `srun --pty` since they should also be run on compute nodes.  If it's hard to get resources allocated, you could also start up an interactive session with `srun --pty /bin/bash` and then run the interactive shells from there.

For batch jobs, you'll use `spark-submit`, or some other script that wraps it. (For utility scripts such as `passim`, `vtrun`, or `pretty-cluster.sh`, see other documentation on this site.) In general, you can submit JVM classes, compiled from scala or java, like so:
```
$ sbatch -c 2 --wrap="spark-submit $SPARK_SUBMIT_ARGS --class vtpassim.MetsAlto SRC_PATH/target/scala-2.10/vtpassim_2.10-0.1.0.jar <other arguments>"
```

To submit python scripts, you would run something like:
```
$ sbatch -c 2 --wrap="spark-submit $SPARK_SUBMIT_ARGS script.py <other arguments>"
```

I've used `sbatch` since the driver programs for these jobs should run on compute nodes.  As with interactive jobs, you could also use `srun` to log into a compute node and then submit batch jobs from there.

## Shutting down your Spark cluster

Use the Slurm `scancel` command to stop the worker and master nodes.  For instance, given the `squeue` listing above, you would run `scancel 10304890` to kill the workers and	`scancel 10304887` to kill the master.

Finally, you can remove the temporary `tmp.XXXXX` directory located in `/gss_gpfs_scratch/<username>/tmp`, unless you want to refer to it for debugging.
