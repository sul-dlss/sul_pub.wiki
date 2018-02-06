
The initial design of the WOS author harvest process is not optimal.  The WOS-API imposes API throttle limits that prevent parallel harvesting processes.  The initial harvesting code is very conservative, using only a single thread to process batches of records, author by author.  These notes below consider how to respect the throttle limits while also applying parallel processes where possible.  The core tenet to increase throughput is to decouple the initial record retrieval from the storage of records in the sul_pub database:

- retrieve records in batches in a serial process to respect throttle limits
- save records to an intermediate queue (background jobs, Kafka, etc)
- integrate records into Publications in parallel

### Serial, batch retrieval from WOS API

- Run an author query to get back WOS-UIDs
  * this uses a single instance of the WOS-client
  * get all the WOS-Links identifiers for all the UIDs
  * remove any UIDs that can be matched to author-contributions via PublicationIdentifiers
  * when matching PublicationIdentifiers - use only identifiers: UID, DOI, PMID, WosItemID (others?)
- For all UIDs that do not match any contributions
  * retrieve the full records and save them to an intermediate store
    ~ key:value store (REDIS) or Kafka topic(s)
    ~ use the author-id + the UID as a compound key
    ~ store the UID full record XML as the value
  * include the Links-API identifiers in there too
  * consider various alternatives for the key:value details
  * a key:value store could help with recovery-mode after a restart

### Parallel integration into the sul_pub database

- Run parallel processes that consume from the key:value store
  * these processes should have no HTTP requests
    ~ they should never hit the WOS-API or the Links-API
    ~ one exception - they might need to queue or spawn some PubMed integration
  * retrieve any author-UID:xml (key:value) data and process it
    ~ see `WebOfScience::ProcessRecords` and `WebOfScience::ProcessRecord`
- once an author:UID record is processed, remove it from the queue (key:value store)
  * or consider keeping some cached data available for a short period of time?
  * a cache might be useful, because not all of the retrieved records are stored in the sul_pub db
  * a cache could also help the harvest in recovery-mode after a restart
  * this depends on whether a WOS-src-record is saved even if it matches existing publication data


### Kafka with Rails

Consider using Kafka with rails, see:

- https://medium.com/@maciejmensfeld/kafka-on-rails-using-kafka-with-ruby-on-rails-part-1-kafka-basics-and-its-advantages-88e80e221ac3
