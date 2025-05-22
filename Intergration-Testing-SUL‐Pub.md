In order to verify sul-pub is working correctly after changes (such as a database migration, or change), it can be beneficial to hit the API as if you are external consumer.  Since the app itself as no UI, the API is how anyone would interface with the app.

This can be done via carefully crafted CURL commands using the API key, which is stored in vault: `puppet/application/sul_pub/prod/api-key` (same for qa/stage etc.)

However, it can be easier to do this via a browser based extension for making REST calls visually.  One such example is called RESTer:

- Chrome: https://chromewebstore.google.com/detail/rester/eejfoncpjfgmeleakejdcanedmefagga
- Firefox: https://addons.mozilla.org/en-US/firefox/addon/rester/

You can then save common API calls, edit the data you are posting and see the responses easily.

## Useful calls to test:

Each call needs to have the following headers:
```
Content-Type: application/json`
CAPKEY: API_KEY_FROM_VAULT_FOR_ENVIRONMENT_TESTED
```

Example calls are below with some sample data.  Note you will need to alter publication IDs, author IDs, etc. to match what actually exists in the database.

1.  Get publications by date: specify a date, get all publications after this date

GET to `/publications.json?changedSince=2024-01-01`

2. Get publication for a specific author: specify an author, get all publications for this author

GET to `/publications.json?capProfileId=35324`

3. Get a specific publication: specify a publication, get details for that publication

GET to `/publications.json/248211`

4. Accept/deny a publication (update contribution): specify a publication and author and contributions attribute, update it

PATCH to `/authorship.json` with JSON like `{"cap_profile_id":"35324","featured":false,"status":"denied","sul_pub_id":"921815"}`

5. Assign an existing publication to an existing author (create contribution):  specify a publication and author and contributions attribute, create it

POST to `/authorship.json` with JSON like `{"cap_profile_id":"35324","featured":false,"status":"approved","visibility":"PUBLIC","sul_pub_id":"921815"}`

6. Create a new manually entered publication (create publication and contribution): specify a publication details and an author, create it

POST to `/publications` with JSON like
```
{"type":"book","title":"Test Title","year":"1938","issn":"32242424","pages":"34-56","author":[{"name":"Peter Mangiafico"}],"authorship":[{"cap_profile_id":35324,"sul_author_id":17853,"status":"APPROVED","visibility":"PUBLIC","featured":true,"additionalProperties":{}}]}
```

7. Update an existing manual publication: specify a publication and new details, update it

PUT to `/publications/921684` with JSON like
```
{"type":"book","title":"Test Title 2","year":"1938","issn":"32242424","pages":"34-56","author":[{"name":"Peter Mangiafico"}],"authorship":[{"cap_profile_id":35324,"sul_author_id":17853,"status":"APPROVED","visibility":"PUBLIC","featured":true,"additionalProperties":{}}]}
```

8. Search by DOI: specify a DOI, return matching publications

GET to `/publications/sourcelookup.json?doi=10.1109/T-PAS.1977.32416`

9. Search by PMID: specify a PMID, return matching publications

GET to `/publications/sourcelookup.json?pmid=12345`

10. Search by title: specify a title, return matching publications

GET to `/publications/sourcelookup.json?title=Noise+Power+Spectra`