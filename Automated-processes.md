We run 2 automated processes on the production and cap-qa machines.  See the config/schedule.rb file for more details.

1. `rake cap:poll[1]`: 
Nightly, we query the CAP API to update authorship records and subsequently run Web of Science harvesting on those changed authors.
1. `rake wos:harvest_authors_update`: 
Every other week, we run ScienceWire harvesting for all authors in the database.

The actual schedule for these processes is defined by the "whenever" gem -- see https://github.com/sul-dlss/sul-pub/blob/master/config/schedule.rb. Only deploys with a role of `harvester` will run these processes -- see https://github.com/sul-dlss/sul-pub/blob/master/config/deploy/production.rb#L1

To determine if they are working is somewhat difficult to assess. You can see whether the processes are being fired by cron by looking at the `log/cron.log` -- generally this file is empty but you can look at its timestamp. 

For CAP authors poller, you can look to see whether profiles are being updated via `rails console`:

```ruby
Author.order('updated_at DESC').limit(10).select(:updated_at) # look at most recent 10 timestamps
```

For harvesting, there are detailed notes on how to debug the harvesting process [here](https://github.com/sul-dlss/sul_pub/wiki/Running-and-Checking-Harvesting-Processes). The quick way to see if any publications are being added is to look at the `publications` table:

```ruby
Publication.order('updated_at DESC').limit(10).select(:updated_at)
```