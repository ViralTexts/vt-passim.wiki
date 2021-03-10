# Sampling from Clusters

When exploring text reuse in all of Chronicling America, Trove, etc., there are too many clusters to read, and organizing just by date or newspaper can give a narrow view.  It sometimes helpful, therefore, to take a random sample of some cluster output, usually subject to some constraints.

To get started, first make sure the `bin` directories for Apache Spark and this `vt-passim` repository are in your `PATH`. On discovery, you could do this by running this command or adding it to your `.bashrc` file:
```
$ export PATH="$PATH:/home/dasmith/src/spark/bin:/home/dasmith/src/vt-passim/binc/vt-passim/bin
```

Then, find some cluster output you want to sample from. This can be any cluster output from passim, but is usually nice to work with the “pretty” output that joins the text passages with newspaper metadata.  For now, let's go to `/home/dasmith/work/corpora/vt` and work with the data in `ca19-20210301-net.out/pretty.parquet`.

Now let's look at the options for the cluster sampling script:
```
$ vtrun sample-clusters.py --help
[lots of ugly spark stuff]
usage: sample-clusters.py [-h] [-f FILTER] [-s SAMPLES] <path> <path>

Sample Clusters

positional arguments:
  <path>                input path
  <path>                output path

optional arguments:
  -h, --help            show this help message and exit
  -f FILTER, --filter FILTER
                        SQL query for reprints (default: size >= 10 AND
                        pboiler < 0.2)
  -s SAMPLES, --samples SAMPLES
                        Number of samples (default: 1000)
```