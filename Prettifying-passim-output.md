By default, [passim](https://github.com/dasmiq/passim) will echo all fields from the input documents when outputting reprinted passages from those documents. It's not usually convenient, however, to include all relevant metadata in the input. Some metadata fields, such as title or place of publication, apply to whole series, so it's simply redundant to echo them for each article in each issue. Perhaps you want to add another metadata field, or perhaps it's appropriate to group together a daily a weekly edition of the same paper for one analysis and not for another.

The utility program `pretty-cluster` facilitates joining cluster output with metadata. It reads the environment variable `SPARK_SUBMIT_ARGS` to determine local spark cluster configuration.

