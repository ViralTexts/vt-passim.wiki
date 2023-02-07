
We use [Apache Spark](https://spark.apache.org/) to run batch jobs and interactive exploration of large datasets.

The [discovery cluster](http://www.northeastern.edu/rc/) run by Research Computing uses [Slurm](http://slurm.schedmd.com/). This page documents setting up a standalone Spark cluster.

## Setting up a standalone Spark cluster

The first step is to add the current spark executable to your path. I've created an alias to track the current stable version:
```
$ export PATH=/home/dasmith/src/spark/bin:$PATH
```
For convenience, you should put this line (without the `$` shell prompt) in `.bashrc` in your home directory. You can double-check that you have the right path by running `which pyspark`, `which sparkR`, etc.  Also, put the following lines in your `.bashrc` to load required dependencies:
```
module load oracle_java/jdk1.8.0_181
```

Then, start up a cluster of spark workers and a master node with:
```
$ source run-saspark.sh
```

This command will create a temporary directory in `/scratch/<username>/tmp` for the spark workers to communicate.  You can delete it after the cluster is stopped.

By default, this will start a cluster with 40 worker processes, each with 5 CPUs, with 8GB of memory per CPU. For large-memory jobs, you might ask for fewer cores and more memory&mdash;e.g., for two CPUs per worker with 20GB each, you would say:
```
$ CORES=2 CMEM=20 source run-saspark.sh
```
You can also change the number of workers with the `WORKERS` variable.

Your environment will now contain the additional variable that looks something like
```
SPARK_SUBMIT_ARGS=--master spark://c0145.discovery.neu.edu:7077 --driver-memory 80G --executor-memory 40G --executor-cores 5
```
which will be useful in invoking programs to connect to your cluster.

You can run `squeue` to see how many of your cluster nodes have started to run. For example
```
$ squeue -u dasmith
       JOBID      PARTITION                         NAME     USER ST       TIME  NODES NODELIST(REASON)
     43784_1        general               saspark-128109  dasmith  R    4:21:09      1 c0191
     43784_2        general               saspark-128109  dasmith  R    4:21:09      1 c0197
     43784_3        general               saspark-128109  dasmith  R    4:21:09      1 c0218
     43784_4        general               saspark-128109  dasmith  R    4:21:09      1 c0220
     43784_5        general               saspark-128109  dasmith  R    4:21:09      1 c0243
     43784_6        general               saspark-128109  dasmith  R    4:21:09      1 c0280
     43784_7        general               saspark-128109  dasmith  R    4:21:09      1 c0282
     43784_8        general               saspark-128109  dasmith  R    4:21:09      1 c0288
     43784_9        general               saspark-128109  dasmith  R    4:21:09      1 c0297
    43784_10        general               saspark-128109  dasmith  R    4:21:09      1 c0203
    43784_11        general               saspark-128109  dasmith  R    4:21:09      1 c0204
    43784_12        general               saspark-128109  dasmith  R    4:21:09      1 c0206
    43784_13        general               saspark-128109  dasmith  R    4:21:09      1 c0207
    43784_14        general               saspark-128109  dasmith  R    4:21:09      1 c0270
    43784_15        general               saspark-128109  dasmith  R    4:21:09      1 c0271
    43784_16        general               saspark-128109  dasmith  R    4:21:09      1 c0274
    43784_17        general               saspark-128109  dasmith  R    4:21:09      1 c0275
    43784_18        general               saspark-128109  dasmith  R    4:21:09      1 c0291
    43784_19        general               saspark-128109  dasmith  R    4:21:09      1 c0292
    43784_20        general               saspark-128109  dasmith  R    4:21:09      1 c0728
    43784_21        general               saspark-128109  dasmith  R    4:21:09      1 c0729
    43784_22        general               saspark-128109  dasmith  R    4:21:09      1 c0108
    43784_23        general               saspark-128109  dasmith  R    4:21:09      1 c0109
    43784_24        general               saspark-128109  dasmith  R    4:21:09      1 c0110
    43784_25        general               saspark-128109  dasmith  R    4:21:09      1 c0199
    43784_26        general               saspark-128109  dasmith  R    4:21:09      1 c0200
    43784_27        general               saspark-128109  dasmith  R    4:21:09      1 c0201
    43784_28        general               saspark-128109  dasmith  R    4:21:09      1 c0304
    43784_29        general               saspark-128109  dasmith  R    4:21:09      1 c0305
    43784_30        general               saspark-128109  dasmith  R    4:21:09      1 c0306
    43784_31        general               saspark-128109  dasmith  R    4:21:09      1 c0103
    43784_32        general               saspark-128109  dasmith  R    4:21:09      1 c0104
    43784_33        general               saspark-128109  dasmith  R    4:21:09      1 c0105
    43784_34        general               saspark-128109  dasmith  R    4:21:09      1 c0106
    43784_35        general               saspark-128109  dasmith  R    4:21:09      1 c0128
    43784_36        general               saspark-128109  dasmith  R    4:21:09      1 c0129
    43784_37        general               saspark-128109  dasmith  R    4:21:09      1 c0130
    43784_38        general               saspark-128109  dasmith  R    4:21:09      1 c0131
    43784_39        general               saspark-128109  dasmith  R    4:21:09      1 c0226
    43784_40        general               saspark-128109  dasmith  R    4:21:09      1 c0227
       43769        general               saspark-128109  dasmith  R    4:21:53      1 c0150
```
Note the lone job (here, 43769) for the master node and the array job (here, 43784) for the workers.  By default, workers run on the `general` queue, which limits jobs to 24 hours.

## Submitting jobs to the Spark cluster

Once at least some workers are running&mdash;you don't need to wait for them all&mdash;you can submit jobs.  For example, you could start up an interactive spark scala shell
```
$ srun --pty --mem=20G spark-shell $SPARK_SUBMIT_ARGS
```
or python shell
```
$ srun --pty --mem=20G pyspark $SPARK_SUBMIT_ARGS
```
or R shell
```
$ srun --pty --mem=20G sparkR $SPARK_SUBMIT_ARGS
```

These commands are prefixed with with `srun --pty` since they should also be run on compute nodes. Allocating enough memory with `--mem=20G` is necessary on the latest slurm installation.  If it's hard to get resources allocated, you could also start up an interactive session with `srun --pty /bin/bash` and then run the interactive shells from there.

For batch jobs, you'll use `spark-submit`, or some other script that wraps it. (For utility scripts such as `passim`, `vtrun`, or `pretty-cluster.sh`, see other documentation on this site.) In general, you can submit JVM classes, compiled from scala or java, like so:
```
$ sbatch -c 2 --wrap="spark-submit $SPARK_SUBMIT_ARGS --class vtpassim.MetsAlto SRC_PATH/target/scala-2.10/vtpassim_2.10-0.1.0.jar <other arguments>"
```

To submit python scripts, you would run something like:
```
$ sbatch -c 2 --wrap="spark-submit $SPARK_SUBMIT_ARGS script.py <other arguments>"
```

I've used `sbatch` since the driver programs for these jobs should run on compute nodes.  As with interactive jobs, you could also use `srun` to log into a compute node and then submit batch jobs from there.

If you include `vt-passim/bin` in your `PATH`, you can use `vtrun` as a shortcut to invoke scripts in `vt-passim/scripts`, like so:
```
$ srun --mem=20G vtrun script.py ...
```

The `vtrun` wrapper script checks `SPARK_SUBMIT_ARGS` so you don't have to add it explicitly.

## Shutting down your Spark cluster

Use the Slurm `scancel` command to stop the worker and master nodes.  For instance, given the `squeue` listing above, you would run `scancel 43784 43769` to kill the workers and the master.

Finally, you can remove the temporary `tmp.XXXXX` directory located in `/scratch/<username>/tmp`, unless you want to refer to it for debugging.
