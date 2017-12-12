### Harvest the records for a single author

```
sunetid='petucket'
author=Author.find_by_sunetid(sunetid);
WebOfScience::Harvester.new.process_author(author)
```

### Fetch a WoS record by UID

```
id = 'WOS:000087898000028'
wos_client = WebOfScience::Client.new(Settings.WOS.AUTH_CODE, :info);
wos_queries = WebOfScience::Queries.new(wos_client);
result = wos_queries.retrieve_by_id(id);

puts result.to_xml
```

### Fetch a WoS record by DOI

```
doi = '10.1118/1.598623'
wos_client = WebOfScience::Client.new(Settings.WOS.AUTH_CODE, :info);
wos_queries = WebOfScience::Queries.new(wos_client);
result = wos_queries.search_by_doi(doi);

puts result.to_xml
```

### Search for WoS records by name

```
name='Mangiafico, Peter'
wos_client = WebOfScience::Client.new(Settings.WOS.AUTH_CODE, :info);
wos_queries = WebOfScience::Queries.new(wos_client);
results = wos_queries.search_by_name(name);

puts results.count
```