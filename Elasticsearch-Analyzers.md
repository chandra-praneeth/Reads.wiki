**Introduction**

* Analyzers are the special algorithms that determine how a string field in a document is transformed into terms in an inverted index.

* Combination of character filters, tokenizers, and token filters create what's called an analyzer.

**Components**

Inside an analyzer is a small processing pipeline consisting of the following phases: 1) Character filtering, 2) Tokenization and 3) Token Filtering

**Analyzer pipeline**
![Analyzer pipeline](https://www.elastic.co/assets/blt51e787daed39eae9/Signatures.svg)
                     
Custom analyzers can be configured via the settings API, at either the index or cluster level

```
PUT /my-index/_settings
{
  "index": {
    "analysis": {
      "analyzer": {
        "customHTMLSnowball": {
         "type": "custom", 
          "char_filter": [
            "html_strip"
          ], 
          "tokenizer": "standard",
          "filter": [
            "lowercase", 
            "stop", 
            "snowball"
          ]  
        }}}}}
```

The intent of the analyzer above is as follows:

* Remove all HTML tags from the source text via the html_strip char filter.

* Break up the text along word boundaries and remove punctuation with the standard tokenizer.

* Lowercase all the tokens.

* Remove tokens that are stopwords, such as 'the', 'and' and other irrelevant common words.

* Stem all the tokens using the snowball token filter.

Each of `tokenizer` and `filter` steps in the pipeline can be custom built, instead of using the standard/default ones
```
"analysis": {
               "filter": {
                  "custom_stop": {
                     "type": "stop",
                     "stopwords": "_english_"
                  },
                  "custom_synonym_filter": {
                     "ignore_case": "true",
                     "type": "synonym",
                     "synonyms": [
                        "bangalore,bengaluru",
                        "gurgaon,gurugram",
                        "delhi,newdelhi",
                        "mumbai,bombay"
                     ]
                  }
               },
               "analyzer": {
                  "custom_analyzer": {
                     "filter": [
                        "lowercase",
                        "custom_stop"
                     ],
                     "char_filter": [
                        "html_strip"
                     ],
                     "type": "custom",
                     "tokenizer": "custom_ngram"
                  },
                  "custom_synonym_analyser": {
                     "filter": "custom_synonym_filter",
                     "tokenizer": "whitespace"
                  }
               },
               "tokenizer": {
                  "custom_ngram": {
                     "token_chars": [
                        "letter",
                        "digit"
                     ],
                     "min_gram": "2",
                     "type": "ngram",
                     "max_gram": "10"
                  }
               }
            }
```

Refer:
1. [Synonym token filter](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-synonym-tokenfilter.html)

2. [All about analyzers - part 1](https://www.elastic.co/blog/found-text-analysis-part-1) and 
   [All about analyzers - part 2](https://www.elastic.co/blog/found-text-analysis-part-2)

3. [Example - StackOverflow](https://stackoverflow.com/questions/41093662/wilcard-search-or-partial-matching-in-elastic-search)
