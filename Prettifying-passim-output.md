By default, [passim](https://github.com/dasmiq/passim) will echo all fields from the input documents when outputting reprinted passages from those documents. It's not usually convenient, however, to include all relevant metadata in the input. Some metadata fields, such as title or place of publication, apply to whole series, so it's simply redundant to echo them for each article in each issue. Perhaps you want to add another metadata field, or perhaps it's appropriate to group together a daily a weekly edition of the same paper for one analysis and not for another.

The utility program `pretty-cluster` facilitates joining cluster output with metadata. It reads the environment variable `SPARK_SUBMIT_ARGS` to determine local spark cluster configuration. See the [[documentation on running spark on our cluster|Spark-on-the-Discovery-Cluster]] for more information. The output of passim on our full newspaper corpus is large enough that, after starting the cluster, it's currently helpful to tweak on configuration variable as follows:
```
$ export SPARK_SUBMIT_ARGS+=' --conf spark.sql.shuffle.partitions=1000'
```

The arguments to `pretty-cluster` are:

1. a file or directory of newspaper series-level metadata in JSON format with `series` as the key. See `/proj/cssh/nulab/corpora/ViralTexts/meta` for a current example;
2. Clustered reprinted passes from output passim. See `hdfs://discovery3:9000/tmp/dasmith/c19-20160402-a50-o08/out.parquet` for one current example;
3. the location to put the output from `pretty-cluster`, with the suffixes .json (the default), .csv., and .parquet indicating the format; and
4. (optionally) a description of a subset of the passim output, in the form of a SQL WHERE-clause.

A simple invocation would thus be:
```
$ pretty-cluster /proj/cssh/nulab/corpora/ViralTexts/meta hdfs://discovery3:9000/tmp/dasmith/c19-20160402-a50-o08/out.parquet output.csv
```

and would result in comma-separated value (CSV) output in output.csv.

Using the optional fourth argument to restrict the clusters would allow you to, for example, select clusters with at least one member belonging to the Europeana corpus:
```
$ pretty-cluster /proj/cssh/nulab/corpora/ViralTexts/meta hdfs://discovery3:9000/tmp/dasmith/c19-20160402-a50-o08/out.parquet output-europeana.csv 'corpus = "europeana"'
```

You might also want clusters that have at least one witness before 1820 and size greater than 10:
```
$ pretty-cluster /proj/cssh/nulab/corpora/ViralTexts/meta hdfs://discovery3:9000/tmp/dasmith/c19-20160402-a50-o08/out.parquet output-early.csv 'date < "1820" and size > 10'
```
The dates in the input to passim are strings, though the cluster sizes are integers, hence the different types in this query.
