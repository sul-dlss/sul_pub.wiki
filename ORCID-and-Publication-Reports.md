## ORCID Report

Produce statistics about the number of profiles users who have gone through ORCID integration and the scope authorized:

```
RAILS_ENV=production bundle exec rake sul:orcid_integration_stats
```

Results: https://docs.google.com/spreadsheets/d/1kT-IXWprFeR5QsPa1x297oMrx7ZWhOLMg2E2H4GZkjA

## Publication Report

Produce statistics about the number of publications imported, number of unique authors, and numbers in each state in the specified time period:

```
RAILS_ENV=production bundle exec rake sul:publication_import_stats['1/1/2022','1/31/2022']
```

Results: https://docs.google.com/spreadsheets/d/17MBdJ3w7KJUCtwNs-DVa8q63atviE5aUaZQkXB2CbxI
