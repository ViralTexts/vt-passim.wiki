This document discusses the data model for passim input and output.  Some fields are required, others are optional, and others are conventional.

## Structuring Input Data

Passim takes as input a sequence of *documents* containing various fields.  Some of these fields are required, some are used if present, and some are simply along for the ride.  In this section, we discuss the data model for passim input with particular application to newspapers.

Passim *requires* only two fields is a set of documents, each with a unique identifier `id` and some text in `text`.  The `text` field has XML semantics, so special characters such as ampersand and less-than should be escaped as entities `&amp;`, `&lt;`, and so on.  XML elements will be ignored by passim and passed through to the output.  The literal names of these fields may be changed from their defaults with the `--id` and `--text` command line options.

If present, passim *interprets* a few other fields, including:
