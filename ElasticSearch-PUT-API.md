# Add a new field to existing index mapping

``` JSON
PUT index-alias/_mapping/<type>
{
   "properties": {
      "new-field": {
         "type": "double"
      }
   }
}
```

# Updating contents of doc 

```JSON
POST index-alias/<type>/<id>/_update
{
   "doc": {
      "field":19
   }
}
```

# Update multiple docs based on query

 `geo_distance` filter to get docs which are close to (0,0)(distance of 0.000001km)


``` JSON
POST index-alias/_update_by_query
{
  "query": {
    "bool": {
      "filter": {
        "geo_distance": {
          "distance": 0.000001, 
          "location": {
            "lat": 0,
            "lon": 0
          }
        }
      }
    }
  },
  "script":{
    "lang": "painless",
    "inline": "ctx._source.field = params.field;",
    "params":{
        "field": 3
     }
  }
}
```