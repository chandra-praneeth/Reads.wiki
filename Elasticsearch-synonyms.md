Many cities have alias names, which if we want to store in ES. 

Now, ES supports different forms of synonyms, which can be referred here: [Using Synonyms](https://www.elastic.co/guide/en/elasticsearch/guide/current/using-synonyms.html).

Handling multi-word synonyms is problematic. See [Why multi-term synonyms are hard?](http://opensourceconnections.com/blog/2013/10/27/why-is-multi-term-synonyms-so-hard-in-solr/).

To avoid the mess of multi-term synonyms, use **simple contraction** with `phrase_queries`. Refer [Simple contraction with phrase queries](https://www.elastic.co/guide/en/elasticsearch/guide/current/multi-word-synonyms.html#_use_simple_contraction_for_phrase_queries).
