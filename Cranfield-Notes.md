# Cranfield Notes

We use the Cranfield collection for testing our search engine, because it provides a set of judged queries for consistent scoring of our algorithm, and it is smaller and therefore easier to quickly test new approaches. The search engine setup for Cranfield works in almost the same way as the normal search engine approach, but harvesting and preprocessing differ slightly.

In essence, the Cranfield collection comes in a single text file with metadata and fulltext fields labeled. We use an `awk` script to parse this into JSON format, and we then use a simple Python script to feed this to our regular indexer. The metadata fields in Cranfield do not include abstracts, as arXiv does, but additionally include the journal in which the document was published, so we have the same number of data fields for each document (title, author, journal, and full text). We do not use the regex filters on Cranfield, because we found that it already satisfies our formatting requirements.

Beyond these changes to preprocessing, everything works exactly the same for Cranfield as for the [main search engine](https://github.com/sharesci/sharesci/wiki/Search-Algorithm).