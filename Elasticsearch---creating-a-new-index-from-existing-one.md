1. Get the mapping and settings of the existing index
```json
GET index-alias/_mapping
GET index-alias/_settings
```

2. Merge the results from above to create the following
```json
{
  "mappings": {},
  "settings": {},
}
```
   **Note:** Remove `provided_name`, `creation_date`, `uuid`, `version` from **settings**, as they are created upon index creation

3. Create a new index
```json
PUT index-timestamp
{
  "mappings": {..},
  "settings": {..},
}
```

4. Move data from one existing index to the newly created one
```json
POST _reindex
{
  "source":{
    "index": "index-alias"
  },
  "dest":{
    "index": "<new_index_created>"
  }
}
```

5. Adjust the aliases. Remove the alias for the existing index.

```json
POST /_aliases
{
   "actions": [
      {
         "remove": {
            "index": "<index_which_has_alias_as_index-alias>",
            "alias": "index-alias"
         }
      },
      {
         "add": {
            "index": "<new_index_created>",
            "alias": "index-alias"
         }
      }
   ]
}
```