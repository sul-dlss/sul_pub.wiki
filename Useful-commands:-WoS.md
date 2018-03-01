### Find cap profile id given a sunet ID

```ruby
sunetid='peter12345'
author=Author.find_by_sunetid(sunetid)
author.author_identities # gives the users alternate names data
```

### Search PubMed for a specific pmid

```ruby
pmid='25277988'
pmclient=PubmedClient.new
pmclient.fetch_records_for_pmid_list([pmid])
```

### Harvest the records for a single author

```ruby
sunetid='petucket'
author=Author.find_by_sunetid(sunetid);
WebOfScience.harvester.process_author(author) # with options?
```

### See the UIDs that would have resulted from a harvest (but don't process)

```ruby
sunetid='petucket'
author=Author.find_by_sunetid(sunetid);
uids = WebOfScience::QueryAuthor.new(author, options).uids
```
### Fetch a WoS record by UID

```ruby
id = 'WOS:000087898000028'
results = WebOfScience.queries.retrieve_by_id([id]);
results.each { |rec| rec.print }
```

```
bundle exec rake wos:publication['WOS:000087898000028']
```

### Fetch a WoS record by DOI

The WOS-API does a partial string match on the DOI, it can return many results.

```ruby
doi = '10.1118/1.598623'
results = WebOfScience.queries.search_by_doi(doi);
results.each { |rec| rec.print }
```

### Search for WoS records by name

```ruby
name='Mangiafico, Peter'
results = WebOfScience.queries.search_by_name(name);
puts results.count
```
### Search for a WoS record by title using WoS API and show the first record

```ruby
title = "ESTIMATION OF THE AVERAGE WARFARIN MAINTENANCE DOSE IN SAUDI POPULATION"
WebOfScience.queries.user_query("TI=\"#{title}\"").next_batch.to_a.first.pub_hash
```

### `WebOfScienceSourceRecord` data

- find all the MEDLINE records
```ruby
records = WebOfScienceSourceRecord.where(database: 'MEDLINE').map {|src| src.record };
record = medline_records.sample;
record.print # view XML
record.pub_hash # data returned by sul_pub API
```
- inspect some random records with PMIDs
```ruby
records = WebOfScienceSourceRecord.where.not(pmid: nil)
  .limit(500)
  .sample(25)
  .map { |src| src.record };
```