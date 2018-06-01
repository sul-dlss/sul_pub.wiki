Pass in a name and a database to search, and get back IDs.  The example below returns JSON for the specified author, up to 5000 max, searching the pubmed database.
Pulled from documentation at https://www.ncbi.nlm.nih.gov/books/NBK25499/#chapter4.ESearch

`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=Casciotti,Karen&field=author&retmode=json&retmax=5000`

you can also specify a `reldate=XXX` parameter to only lookback the specified number of days
