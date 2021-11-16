(until openapi spec available - see #1413)

## Available Endpoints

### Force an immediate harvest of a given author
```
POST /authors/:cap_profile_id/harvest.json
```

### Create or update an authorship record, i.e. an association between an existing publication and an existing author. 
The POST operation will create or update an existing record.  Authors can be identified using `cap_profile_id` or `sul_author_id` (primary key on our author table). Publications can be identified using `sul_pub_id` (primary key on our publications table), `pmid`, `sw_id`, or `wos_uid`.  At least one author identifier and one publication identifier are required.  Example JSON shown below with allowed values for the attributes.

```
POST /authorship.json
```

```
{"cap_profile_id":"cap_profile_id","featured":[true|false],"status":"[approved|denied]","visibility":"[public|private]","sul_pub_id":"sul_pub_id"}
```

### Update an authorship record, i.e. an association between an existing publication and an existing author. 

The PATCH request option allows partial (or full) attribute updates on an existing contribution (association between a publication and an author). It will not create any new authors, publication or contributions. You send a PATCH request with JSON data. It requires a `sul_pub_id` (primary key on our publication table) to identify an *existing* publication (it does not accept a 'pmid' or 'sw_id').  It accepts `sul_author_id` (primary key on our author table) or `cap_profile_id` to identify an *existing* author.  If it can find an *existing* contribution for the given author and publication, it will update any of the contribution attributes: `featured`, `status`, or `visibility`.  Any or all of these can be included in the JSON payload.  Any attributes that are not given should not be changed. It thus allows partial updating for an existing contribution record. Example JSON shown below with allowed values for the attributes.

```
PATCH /authorship.json
```

```
{"cap_profile_id":"cap_profile_id","featured":[true|false],"status":"[approved|denied]","visibility":"[public|private]","sul_pub_id":"sul_pub_id"}
```


