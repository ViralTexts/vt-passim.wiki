We use [Apache Spark](https://spark.apache.org/) to run batch jobs and interactive exploration of large datasets.

The [discovery cluster](http://www.northeastern.edu/rc/) run by Research Computing uses [Slurm](http://slurm.schedmd.com/). This page documents setting up a standalone Spark cluster.

## Setting up a standalone Spark cluster

The first step is to add the current spark executable to your path. At the moment, we're using version 2.0.0:
```
$ export PATH=/home/dasmith/src/spark-2.0.0-bin-without-hadoop/bin:$PATH
```
For convenience, you should put this line (without the `$` shell prompt) in `.bashrc` in your home directory. Also, put the following lines in your `.bashrc`:
```
module load slurm-14.11.8
module load gnu-4.4-compilers
module load platform-mpi
module load gnu-4.8.1-compilers
module load fftw-3.3.3
module load oracle_java_1.8u60
module load hadoop-2.4.1
```

Then, request an interactive node for the spark master and driver programs:
```
$ srun --pty -p interactive-10g /bin/bash
```
You might choose to use other queues, such as `ht-10g`, if `interactive-10g` is full.

Once you're logged into the interactive shell, run the following script to start the standalone spark cluster:
```
$ source saspark-c5.sh
```
Importantly, you should run this command in a directory (1) where you have write privileges and (2) that is accessible to all nodes on the cluster, such as your /gss_gpfs_scratch or /scratch directories. (Your /home directory is usually a bad location, since NFS will suffer under the load.) This will allow all the worker processes on different machines to write their logs and scratch files to a common location, by default a random subdirectory called something like `tmp.XXXXX` in the current directory. After you stop the standalone cluster, as described below, you can remove this temporary directory.

If you run this script with `source' as above, your environment will now contain the additional variable
```
SPARK_SUBMIT_ARGS=--master spark://compute-0-001:7077 --driver-memory 80G --executor-memory 40G --executor-cores 5
```
which will be useful in invoking programs to connect to your cluster. The `--master` argument will be automatically set to whatever interactive machine you invoke it from.

You can run `squeue` to see when your cluster nodes have started to run. For example
```
$ squeue
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
            2425_1 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-001
            2425_2 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-001
            2425_3 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-001
            2425_4 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-002
            2425_5 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-002
            2425_6 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-002
            2425_7 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-003
           2425_10 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-008
           2425_11 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-008
           2425_13 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-009
           2425_14 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-009
           2425_15 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-009
           2425_16 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-010
           2425_17 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-010
           2425_18 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-010
           2425_19 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-011
           2425_20 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-011
           2425_21 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-011
           2425_22 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-012
           2425_23 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-012
           2425_24 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-012
           2425_25 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-013
           2425_26 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-013
           2425_27 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-013
           2425_28 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-014
           2425_29 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-014
           2425_30 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-014
           2425_31 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-015
           2425_32 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-015
           2425_33 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-015
           2425_34 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-016
           2425_35 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-016
           2425_36 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-016
           2425_37 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-017
           2425_38 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-017
           2425_39 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-017
           2425_40 ser-par-1  saspark  dasmith  R      43:27      1 compute-0-018
              2344    ht-10g     bash  dasmith  R    1:13:25      1 compute-0-005
```
By default, there are running on the `ser-par-10g` queue, which limits jobs to 24 hours.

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

At present, you need to kill the master and the workers separately. Use the SLURM `scancel` command to kill the worker jobs. For instance, in the `squeue` listing above, the workers all shared job number 2425 in the first column. All you need to do is run `scancel 2425`.

To kill the master, if you are still logged into the original interactive shell, you can run `jobs` to see local background jobs. For example:
```
$ jobs
[1]+  Running                 "$sbin"/run-master.sh &
```
Simply run `kill %1` to kill it. If you've already logged out of the interactive shell, use `scancel` to kill the remaining process if necessary.

Finally, you can remove the temporary `tmp.XXXXX` directory, located in the directory where you started the spark cluster, unless you want to refer to it for debugging.
