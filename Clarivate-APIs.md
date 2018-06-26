# Summary of Clarivate APIs

## The Links Article Match Retrieval Service

This API is intended to operate at the publication level when you know the publications you are looking for.

Examples:
* I know the WoSUID, can you tell me if it has a DOI or PMID?  
* I know the WoSUID, can you tell me how many times this paper has been cited? (edited)

Documentation: 
http://ipscience-help.thomsonreuters.com/LAMRService/WebServicesOverviewGroup/overview.html

## The Web Services Expanded API 

This API is intended to search for publications by other criteria

Examples:
* I want to know which publications have been authored by Russ Altman, the response will include the WosIDs and most of the metadata for those records. LinksAMR could then be used to do updates to those known publications.

Documentation for the older SOAP based API:
http://ipscience-help.thomsonreuters.com/wosWebServicesExpanded/WebServicesExpandedOverviewGroup/Introduction.html

Documentation for the REST based API:
https://developer.clarivate.com/swagger-ui/?url=/apis/wos/swagger
https://developer.clarivate.com/apis


# Web of Sciences Expanded API Notes
* DOI search (via DO search parameter)
    1. Case insensitive
    2. Partial matches are returned (i.e. a partial DOI search can return more than one entry)
* Query for incremental updates based on time:
We have a parameter that can be set for database update date, not pub year date.  See this link in the documentation:  http://ipscience-help.thomsonreuters.com/wosWebServicesExpanded/WebServiceOperationsGroup/WSPremiumOperations/wokSearchGroup/search.html.  Look at the symbolicTimeSpan.  That is the load date, or the date when the pubs were added to WoS database.  If you are using every 2 weeks, the parameter would be ‘2week’ for the symbolicTimeSpan attribute.
* For the name searching, add the additional variant of Last Name, FirstInitialMiddleInitial (e.g. Smith, AJ). You can also use the “*” as a wildcard, but that could produce some false hits, so adding the extra variant will help find all pubs. Using just the full first name will unfortunately miss papers before 2008 I believe, since prior to 2008, WoS only used author first and middle initial, not full names.  So older papers will be missed as well.  It is a fine balance, but any sort of ID, either ORCID or ResearcherID would help here.
* Symbolic Time Span parameter. 
The symbolicTimeSpan element defines a range of load dates. The load date is the date when a record was added to a database. If symbolicTimeSpan is specified, the timeSpan parameter must be omitted.  If timeSpan and symbolicTimeSpan are both omitted, then the maximum publication date time span will be inferred from the editions data.
  - The documented values are strings: '1week', '2week', '4week' (prior to today)
  - the actual values it accepts are any value of "Nweek" for 1 < N < 53, or "Nyear" for 1 <= N < 10