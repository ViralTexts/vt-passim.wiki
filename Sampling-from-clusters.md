When exploring text reuse in all of Chronicling America, Trove, etc., there are too many clusters to read, and organizing just by date or newspaper can give a narrow view.  It sometimes helpful, therefore, to take a random sample of some cluster output, usually subject to some constraints.

To get started, first make sure the `bin` directories for Apache Spark and this `vt-passim` repository are in your `PATH`. On discovery, you could do this by running this command or adding it to your `.bashrc` file:
```
$ export PATH="$PATH:/home/dasmith/src/spark/bin:/home/dasmith/src/vt-passim/bin"
```

Then, find some cluster output you want to sample from. This can be any cluster output from passim, but is usually nice to work with the “pretty” output that joins the text passages with newspaper metadata.  For now, let's go to `/home/dasmith/work/corpora/vt` and work with the data in `ca19-20210301-net.out/pretty.parquet`.

Now run the following command to look at the options for the cluster sampling script:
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

(This command has the ulterior side effect of downloading spark dependencies on the compute node.) The output shows that by default, we will get one text from 1000 distinct clusters. (To be precise, we will get the data from one distinct newspaper issue from 1000 distinct clusters. If there is more than one passage from the same issue in a clusters, we'll get all of them.)  We can choose to get only 100 samples with the `--samples 100` argument.

By default, we're also sampling clusters that have at least 10 texts and less than 20% “boilerplate”. defined as reprinting between different issues of the same newspaper series.  This `--filter` argument is expressed as a query using the [SQL syntax here](http://spark.apache.org/docs/latest/api/sql/index.html).  If, for example, we wanted to sample only from texts that contained the word ‘recipe’, but still make sure that clusters had at least 10 texts and less than 20% boilerplate, we could use the `rlike` regular expression matching operator and wrap this query in double quotes:
```
--filter "text rlike 'recipe' AND size >= 10 AND pboiler < 0.2"
```
In this query, you can refer to any field in the cluster dataset you're sampling from.

Putting it all together, we prepend the `sprun` command to spin up a spark cluster, run our command, and then stop the cluster. The final argument should be the name of a new direction in a location you can write to:
```
$ sprun vtrun sample-clusters.py --samples 1000 --filter "text rlike 'recipe' AND size >= 10 AND pboiler < 0.2" ca19-20210301-net.out/pretty.parquet <output directory>

```

This will output a single CSV file in the output directory.  The fields will be the same as the ones in the input clusters.  To see the output, for the particular example command above, look in `ca19-20210301-net.out/sample1k-0308-recipe.csv/part-*`
