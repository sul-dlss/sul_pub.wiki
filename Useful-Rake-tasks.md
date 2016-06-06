## CAP

* `rake cap:poll[1]` is the nightly processes to update and harvest authors
* `rake cap:poll_data_for_cap_profile_id[12345] will print out the profile data from CAP for the given `cap_profile_id`
* `rake cap:poll_for_cap_profile_id[12345] will update and harvest the given `cap_profile_id`

## ScienceWire

* `rake sw:fortnightly_harvest` is the biweekly process to harvest publications for all authors.
* `rake sw:cap_profile_harvest[12345]` will harvest for a given `cap_profile_id`
* `rake sw:cap_profile_harvest_alt_names[12345]` will harvest for a given `cap_profile_id` including the alternate names data

## PubMed

* `rake pubmed:publication[12345]` will print out the return data from PubMed for the given `pmid`