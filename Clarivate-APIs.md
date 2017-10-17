# Summary of Clarivate APIs

## The Links Article Match Retrieval Service

This API is intended to operate at the publication level when you know the publications you are looking for.

Examples:
* I know the WoSID, can you tell me if it has a DOI or PMID?  
* I know the WoSID, can you tell me how many times this paper has been cited? (edited)

Documentation: 
http://ipscience-help.thomsonreuters.com/LAMRService/WebServicesOverviewGroup/overview.html

## The Web Services Expanded API 

This API is intended to search for publications by other criteria

Examples:
* I want to know which publications have been authored by Russ Altman, the response will include the WosIDs and most of the metadata for those records. LinksAMR could then be used to do updates to those known publications.

Documentation:
http://ipscience-help.thomsonreuters.com/wosWebServicesExpanded/WebServicesExpandedOverviewGroup/Introduction.html


# Web of Sciences Expanded API Notes
* DOI search (via DO search parameter)
    1. Case insensitive
    2. Partial matches are returned (i.e. a partial DOI search can return more than one entry)
* Query for incremental updates based on time:
We have a parameter that can be set for database update date, not pub year date.  See this link in the documentation:  http://ipscience-help.thomsonreuters.com/wosWebServicesExpanded/WebServiceOperationsGroup/WSPremiumOperations/wokSearchGroup/search.html.  Look at the symbolicTimeSpan.  That is the load date, or the date when the pubs were added to WoS database.  If you are using every 2 weeks, the parameter would be ‘2week’ for the symbolicTimeSpan attribute.