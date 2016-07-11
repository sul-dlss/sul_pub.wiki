See
  - https://docs.mongodb.com/manual/tutorial/query-documents/
  - https://github.com/sul-dlss/sul-pub-mongo

A mongo query to find SW records without a `WoSItemID` value, i.e.:
```js
db.getCollection('publications').find({provenance: "sciencewire", "identifier.type": {$ne: "WoSItemID"} }).count()
```
To inspect some data, using a projection:
```js
db.getCollection('publications').find({provenance: "sciencewire", "identifier.type": {$ne:  "WoSItemID"} }, { provenance: true, identifier: true }).limit(10)
```
