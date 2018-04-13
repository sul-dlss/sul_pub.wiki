SEE [COMMON TASKS](https://github.com/sul-dlss/sul_pub/wiki/Useful-commands:-WoS) PAGE FOR MORE USEFUL INFORMATION 
## CAP

* `rake cap:poll[1]` is the nightly processes to update and harvest authors
* `rake cap:poll_data_for_cap_profile_id[12345] will print out the profile data from CAP for the given `cap_profile_id`
* `rake cap:poll_for_cap_profile_id[12345] will update and harvest the given `cap_profile_id`

## PubMed

* `rake pubmed:publication[12345]` will print out the return data from PubMed for the given `pmid`

## Rails runner scripties

```
cd sul_pub/current
bundle exec rails runner script/file.rb
```

* `refresh_existing_authors.rb` fetches all existing CAP profiles and updates the profile data, including alternate names.
* `missing_wos_ids.rb` updates publications with a `sciencewire` provenance without a `WoSItemID` identifier.