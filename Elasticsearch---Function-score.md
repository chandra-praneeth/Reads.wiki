```JSON
{
  "query": {
    "bool": {
      "must": {
        "function_score": {
          "functions": [
            {
              "desc": "docs with location field at the origin or within the offset from origin will have full weight and score decreases for every 1km(scale) at a rate of 0.5(decay)",
              "gauss": {
                "location": {
                  "origin": "a, b",
                  "offset": "0.25km",
                  "scale": "1km",
                  "decay": 0.5
                }
              },
              "weight": ""
            },
            {
              "desc": "multiply the value in the field-x with given factor and add it to final score",
              "field_value_factor": {
                "field": "field-x",
                "factor": "<+ve/-ve>"
              }
            },
            {
              "script_score": {
                "script": {
                  "lang": "painless",
                  "params": {
                    "a": "v1",
                    "b": "v2",
                    "c": "v3",
                    "d": "v4"
                  },
                  "inline": "script to return score dynamically, leveraging doc and params values"
                }
              }
            },
            {
              "desc": "Binary type - full weight (OR) 0 depending on the filter match",
              "filter": {
                "multi_match": {
                  "fields": [
                    "field",
                    "another-field"
                  ],
                  "query": "value"
                }
              },
              "weight": "wt"
            }
          ],
          "score_mode": "sum"
        }
      }
    }
  }
}
```

  