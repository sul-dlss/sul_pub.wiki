This page enumerates common support tasks that you may encounter, and suggests paths forward, often using commands on the "[Useful commands](https://github.com/sul-dlss/sul_pub/wiki/Useful-console-commands-(harvest,-WoS,-Pubmed,-others))" page.

## Manually Import Publications For An Author

This request comes in typically via a HelpSU ticket to the Profiles project manager, and then gets routed to the sul-pub team.  Basically, the queries we send for harvesting do not always get all of an authors publications, either because of name ambiguity problems or previous institutions, or both.  Steps to take:

1. Confirm/request (via the Profiles project manager ) that the author update their "publication settings" in Profiles so that they have previous institutions listed.  This makes the query more robuts by adding "alternate_identities" to their primary identity.  This is all on the user, and will result in a new harvest being run the day after they update their profile.

2. Manually import a list of publication IDs for the user.  This requires manually searching the Web of Science via the UI and fetching and confirming publications.  I have relied on Grace Baysinger or someone else in the library with more expertise to run these manual searches and give me a list of IDs to import.  The technical process to import is [outlined here](https://github.com/sul-dlss/sul_pub/wiki/Manual-import-of-pubs-using-CSV-of-WoSIDs)

## Delete Excess Publications For An Author

If an author has lots and lots of publications, it is likely many of them are incorrect matches.  This request also comes in typically via a HelpSU ticket to the Profiles project manager, and then gets routed to the sul-pub team.  Steps to take:

1. Confirm if we really want to delete publications for a given author.  This is destructive and should be done cautiously, and also requires the Profiles team to delete from their database so the library sul-pub system and the profiles system can remain in sync.

The alternative is for the user to "deny" the publications in the Profiles UI, which is a better and safer choice for smaller numbers and requires no technical intervention, but perhaps too onerous if its in the hundreds or thousands.

2. Use the rake task outlined [here under "author publication cleanup"](https://github.com/sul-dlss/sul_pub/wiki/Useful-console-commands-(harvest,-WoS,-Pubmed,-others)#author-publication-cleanup) to delete them.  You can use date ranges and publication provenance (i.e. source of publication) to limit the deletions.

3. Follow up with the profiles team about what you did so they can delete from their end.

