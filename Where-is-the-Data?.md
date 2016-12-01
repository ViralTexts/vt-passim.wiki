# Where is/are the Data?

## Original Data

Describe locations of various corpora in `/proj/cssh/nulab/corpora`

## Metadata

Some metadata `/proj/cssh/nulab/corpora/ViralTexts/meta/`

## Imported data

Say something about listing files with `hadoop fs -ls ...` and other HDFS commands.

Raw newspapers in `hdfs://discovery3:9000/user/dasmith/corpora/serial`.

Nineteenth-century newspapers with deduplicated series in `hdfs://discovery3:9000/user/dasmith/corpora/c19-20161123.parquet`. The date is appended since changing the corpus will change clustering results.

## Clustering Output

One output, with some buggy Gale series information, in `hdfs://discovery3:9000/user/dasmith/runs/c19-20161123-a50-o08/out.parquet`

Joined with metadata in `hdfs://discovery3:9000/user/dasmith/runs/c19-20161123-a50-o08/pretty.parquet`.

In CSV format `/home/dasmith/work/corpora/ca/c19-20161123-a50-o08/pretty.csv`



