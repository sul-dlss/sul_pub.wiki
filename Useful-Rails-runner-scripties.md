The Rails runner scripties are run like so:

```
cd sul-pub/current
bundle exec rails runner script/file.rb
```

* `refresh_existing_authors.rb` fetches all existing CAP profiles and updates the profile data, including alternate names.