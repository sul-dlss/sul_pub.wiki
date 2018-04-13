The Rails runner scripties are run like so:

```
cd sul_pub/current
bundle exec rails runner script/file.rb
```

* `refresh_existing_authors.rb` fetches all existing CAP profiles and updates the profile data, including alternate names.
* `missing_wos_ids.rb` updates publications with a `sciencewire` provenance without a `WoSItemID` identifier.