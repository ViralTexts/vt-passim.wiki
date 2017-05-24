This document discusses the data model for passim input and output.  Some fields are required, others are optional, and others are conventional.

## Structuring Input Data

Passim takes as input a sequence of *documents* containing various fields.  Some of these fields are required, some are used if present, and some are simply along for the ride.  In this section, we discuss the data model for passim input with particular application to newspapers.

Different collections will be divided into documents in different ways.  The [Chronicling America](chroniclingamerica.loc.gov) collection is a series of pages, whereas the [Trove newspaper collection](trove.nla.gov.au/newspaper) is segmented into articles.  We have tried to use the most granular segmentation that allows documents to be *exchangeable*.

Passim *requires* only two fields is a set of documents, each with a unique identifier `id` and some text in `text`.  The `text` field has XML semantics, so special characters such as ampersand and less-than should be escaped as entities `&amp;`, `&lt;`, and so on.  XML elements will be ignored by passim and passed through to the output.  The literal names of these fields may be changed from their defaults with the `--id` and `--text` command line options.

If present, passim *interprets* a few other fields, including:
   * `series`: Passim will not align documents sharing the same series.  This allows you to avoid wading through repeated mastheads and advertisements in newspapers in the same series or running heads in the same book.  The name of this field may be changed with the `--group` command-line option.
   * `date`: If present, passim interprets this field as a string and uses it to sort reprints in each output cluster.
   * `pages`: This field contains standoff markup to map spans in the `text` field to physical pages and regions on page images.  Passim uses this field to calculate the bounding box(es) of reprinted passages.
   * `locs`: This field contains standoff markup to maps spans in the `text` field to locations in a canonical citation scheme such as Bible book, chapter, and verse, Stephanus pages of Plato, etc.

Passim passes all other fields unchanged into the output.  If, for example, we are working with Trove, which has a `category` field with values like ``Advertisement'' and ``News'', then every passage in the output from Trove would have a `category` field.

As we merge data from several sources, the number of fields in passim's input (and thus output) will tend to increased as we take the union of the fields in the constituent sources.  The Trove collection has `category`; the Gale collections have `altSource` (for a tagline indicating the exchange paper) and `heading` (for the headline); and so on.  If a field in passim's input or output is not mentioned in this document, it probably came from one of the source collections.

We should note that we might not want all available metadata to be attached to be carried along in the text corpus.  The place of publication of a newspaper, for example, more naturally belongs to a newspaper series as a whole---or, in unsettled times, to individual issues of that newspapers---than it does to each page or article.  We might therefore prefer to associate documents with foreign keys, such as `series` or `issue`, so that we can join passim's input, or output, with appropriate metadata as needed.

### Conventional Structural Metadata for Newspapers

While very few fields are required by passim, we may, as we suggested above, wish to associate more structural metadata with each document in order to support later analysis.  When importing newspapers from various sources, we have included the following conventional fields:
   * `issue`: All pages, or articles, in the same issue should share this key.  For consistency, this field is present even when the document is the whole issue, as for unsegmented magazine issues in the Making of America collection.
   * `seq`: This is an integer that allows us to recover the ordering of pages or articles within an issue.
   * `ed`: This field is a string the allows us to order multiple issues of the same newspaper on the same date.
   * `series`: As noted above, all documents in the same newspaper series should share this key.  Library catalogs tend to be very ``splitty'', creating new series whenever a newspaper changes its title, e.g., by prepending ``The'' to its name.  In most cases, the precise granularity of series will not affect passim's output too drastically and can be explored after the fact.

## Passim's Cluster Output

