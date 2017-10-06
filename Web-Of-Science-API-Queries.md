### Find DOI Records

The WoS technical support advisor indicates that the `DO` field queries are:
- partial string matches
- case insensitive

This presents problems for accurate matching of DOI identifier strings.  See related issues and work in
- https://github.com/sul-dlss/sul_pub/issues/241
- https://github.com/sul-dlss/sul_pub/pull/242

```ruby
dois = PublicationIdentifier.where(identifier_type: 'DOI').limit(200).sample(10).map do |pub_id|
  pub_id[:identifier_uri] || pub_id[:identifier_value]
end
doi_records = dois.compact.map {|doi| sleep(1); wos_queries.search_by_doi(doi) }
# prune the results that failed to match a DOI
doi_records = doi_records.reject {|rec| rec.rec_nodes.empty? }
```
Then extract identifiers from the records, when they are available, e.g.
```ruby
doi_records.map {|rec| rec.doc.search('identifier').map {|id| "#{id['type']}: #{id['value']}" } }
=> [
["issn: 0002-7863", "doi: 10.1021/ja310831m"], 
["issn: 0091-7613", "doi: 10.1130/G31449.1", "xref_doi: 10.1130/G31449.1"], 
["issn: 0002-8703", "eissn: 1097-5330", "doi: 10.1016/j.ahj.2013.05.024"], 
["issn: 0278-7407", "art_no: ARTN TC2006", "doi: 10.1029/2007TC002172"]]
```
