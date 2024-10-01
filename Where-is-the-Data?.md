# Where is/are the Data?

## Original Data

Describe locations of various corpora in `/work/proj_cssh/nulab/corpora` and `/work/nulab/corpora`.

## Metadata

Processed series-level metadata in JSON format is in `/scratch/dasmith/corpora/vt/meta`.  Most of hte non-Chronicling America metadata has been hand-corrected.  From the symbolic links in that directory, you can see that the manually maintained metadata files are in https://github.com/ViralTexts/vt-passim/tree/master/data/meta

## Imported data

The newspaper data imported from these various sources into a common parquet format is in `/scratch/dasmith/corpora/vt/serial`.

Snapshots of the nineteenth-centry data used as input to _Viral Texts_ and other runs are in directories named `/scratch/dasmith/corpora/vt/c19-*.parquet`.

Snapshots of the data for the _Virality of Racial Terror_ project are in directories named `/scratch/dasmith/corpora/vt/vrt-*.parquet` and span 1863&ndash;1922.

These snapshots differ from the imported data in `serial` not only in their data-range restrictions but also in having copies of the same series on the same data deduplicated if they do not have different edition labels.1

## Clustering Output

Clustering output lives in directories named `/scratch/dasmith/corpora/vt/c19-*.out`.

