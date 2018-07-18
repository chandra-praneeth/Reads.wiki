# Mapping of a field

`GET index-alias/_mapping/field/field-name-includes-regex`

# Regexp querying
```JSON
GET index-alias/_search
{
  "_source":["field"],
  "query": {
    "regexp":{
      "field": ".*cloud.*"
    }
  }
}
```
# Analyzing a text field using analyzer 

```JSON
GET  index-alias/_analyze
{
    "analyzer": "analyzer_defined_already",
    "text": "complete strange is the synonym"
}
```

# Find documents which have a field existing
```JSON
GET index-alias/_search
{
   "_source": ["field"],
   "query": {
      "bool": {
         "must": [
            {
               "exists": {
                  "field": "field"
               }
            }
         ]
      }
   }
}
```
# Aggregations
 Find unique values of a field and select an id(doc_id) for each bucket/unique value and also sort buckets
```JSON
GET index-alias/_search
{
    "size": 0,
    "aggs":{
        "name": {
            "terms":{
                "field": "field-x",
                "size": 20,
                "order": {
                    "min_agg": "asc/desc"
                }

            },
            "aggs":{
                "agg-name":{
                    "top_hits":{
                        "size": 1,
                        "_source": ["id"]
                    }
                },
                "min_agg": {
                    "min": {
                        "field": "id"
                    }
                }
            }
        }
    }
}
```

# Sub aggregations

 Includes **filter and terms aggregations**(sub aggregations). Note `size` and `min_doc_count` fields acting as filters for inner most aggregations.

 Note that `text` fields cannot be aggregated upon, hence use `keyword` fields

```JSON
GET index-alias/_search
{
   "size": 0,
   "aggs": {
      "filter_by_field": {
         "filter": {
            "term": {
               "field.keyword": "hello world"
            }
         },
         "aggs": {
            "group_by_another_field": {
               "terms": {
                  "field": "another_field.keyword"
               },
               "aggs": {
                  "group_by_yet_another_field": {
                     "terms": {
                        "field": "yet_another_field",
                        "size": 100,
                        "min_doc_count": 61
                     }
                  }
               }
            }
         }
      }
   }
}
```
# Nested Path in Bool query
Read about [nested-objects](https://www.elastic.co/guide/en/elasticsearch/reference/current/nested.html)
```JSON
GET index_alias/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "nested": {
            "path": "Fruits",
            "query": {
              "term": {
                "Fruits.name.keyword": "Apple"
              }
            }
          }
        },
        {
          "nested": {
            "path": "Fruits",
            "query": {
              "match": {
                "Fruits.name.keyword": "Orange"
              }
            }
          }
        }
      ]
    }
  }
}
```
# Stats bucket and Bucket script aggregation
Read about [bucket-script-aggregation](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-pipeline-bucket-script-aggregation.html)
```JSON
GET shakespeare/_search
{
  "size": 0,
  "aggs": {
    "agg-NAME": {
      "terms": {
        "field": "play_name",
        "size": 10
      },
      "aggs": {
        "stats_bucket":{
          "stats":{
            "field": "line_id"  
          }
        },
        "script": {
          "bucket_script": {
            "buckets_path": {
              "min_stats": "stats_bucket.min",
              "max_stats": "stats_bucket.max"
            },
            "script": "params.max_stats - params.min_stats"
          }
        }
      }
    }
  }
}
```



