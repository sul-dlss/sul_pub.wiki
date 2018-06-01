Pass in a name and a database to search, and get back IDs.  The example below returns JSON for the specified author for either Stanford or Princeton, up to 5000 max, searching the pubmed database.
Pulled from documentation at https://www.ncbi.nlm.nih.gov/books/NBK25499/#chapter4.ESearch

`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=Casciotti,Karen[author] AND (princeton[AD] OR stanford[AD])&retmax=5000&retmode=json`

you can also specify a `reldate=XXX` parameter to only lookback the specified number of days
