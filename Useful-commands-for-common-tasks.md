These are either `rails console` ruby or `rake` task commands for various common tasks.

* Harvest all publications for a single author given a cap profile id (both alternate names on and off)

```ruby
AuthorHarvestJob.new.perform(cap_profile_id, harvest_alternate_names: true)
```

* show publications that would be harvested for a given cap profile id (both alternate names on and off) but not actually add them to the profile

```ruby
author = Author.find_by_cap_profile_id(12345)
ids_to_harvest = ScienceWire::HarvestBroker.new(author, ScienceWireHarvester.new, alternate_name_query: true).generate_ids
pubs = ids_to_harvest.collect { |swid| ScienceWireClient.new.get_sw_xml_source_for_sw_id(swid) }
titles = pubs.collect { |i| i.at_xpath('//PublicationItem/Title').text }
```

* find cap profile id given a sunet ID

```ruby
Author.find_by_sunetid(sunetid)
```

* pull latest author data from SUL-CAP given a cap profile id

```
rake cap:poll_for_cap_profile_id[12345]
```

* show all publications for given a cap profile id

```ruby
author = Author.find_by_cap_profile_id(12345)
author.publications
author.approved_publications
```

* search ScienceWire for a specific sciencewire_id

```ruby
sciencewire_id='42708914'
client=ScienceWireClient.new
client.get_full_sciencewire_pubs_for_sciencewire_ids([sciencewire_id]) # new code with alternate name searching
# client.get_full_sciencewire_pubs_for_sciencewire_ids(sciencewire_id) # old code without alternate name searching (currently still in prod)
```

* search PubMed for a specific pmid

```ruby
pmid='25277988'
pmclient=PubmedClient.new
pmclient.fetch_records_for_pmid_list([pmid])
```

* search all sources by pmid; order is local database, then sciencewire, then pubmed

```ruby
pmid='25277988'
result=PubmedHarvester.search_all_sources_by_pmid([pmid])
```

* Update the pub-hash for a publication from the ScienceWire source record (as cached in our database, no new pull from ScienceWire)
```ruby
sciencewire_id='42708914'
publication=Publication.where(:sciencewire_id=>sciencewire_id)[0]

sw_source=SciencewireSourceRecord.where(:sciencewire_id=>sciencewire_id)[0]
sw_source.source_data # edit the record if needed
sw_source.save

pub_hash=SciencewireSourceRecord.get_sciencewire_hash_for_sw_id(sciencewire_id)
publication.build_from_sciencewire_hash(pub_hash)
publication.save

```