### Movies-v8
```
{
    "mappings": {
        "movie" : {
            "properties": {
                "actors" : {
                    "type" : "text",
                    "fields": {
                        "keyword" : {
                            "type": "keyword",
                            "ignore_above": 256
                        }
                    }
                },
                "director" : {
                    "type" : "text",
                    "fields": {
                        "keyword" : {
                            "type": "keyword",
                            "ignore_above": 256
                        }
                    }
                },
                "genres" : {
                    "type" : "text",
                    "fields": {
                        "keyword" : {
                            "type": "keyword",
                            "ignore_above": 256
                        }
                    }
                },
                "plot":{
                    "type" : "text",
                    "fields": {
                        "keyword" : {
                            "type": "keyword",
                            "ignore_above": 256
                        }
                    },
                    "analyzer": "custom_plot_analyzer"
                },
                "plot-detailed" : {
                    "type" : "text",
                    "fields": {
                        "keyword" : {
                            "type": "keyword",
                            "ignore_above": 256
                        }
                    },
                    "analyzer": "custom_plot_analyzer"
                },
                "popularity" : { "type" : "float" },
                "releaseDate" : { "type" : "date" },
                "runtime" : { "type" : "long" },
                "tagline" : {
                    "type" : "text",
                    "fields": {
                        "keyword" : {
                            "type": "keyword",
                            "ignore_above": 256
                        }
                    }
                },
                "title" : {
                    "type" : "text",
                    "fields": {
                        "keyword" : {
                            "type": "keyword",
                            "ignore_above": 256
                        }
                    }
                }
            }
        }
    },
    "settings": {
        "analysis": {
            "analyzer": {
                "custom_plot_analyzer": {
                    "type" : "custom",
                    "tokenizer" : "standard",
                    "filter" : [
                        "lowercase",
                        "asciifolding",
                        "stopword_filter",
                        "phrase_token_filter",
                        "trim",
                        "unique"
                    ]
                }
             },
             "filter": {
                 "stopword_filter" : {
                     "type" : "stop",
                     "stopwords": [ "and", "is", "the", "a", "are", "was", "an", "to", "such", "as", "there", "then", "these"]
                 },
                 "phrase_token_filter" : {
                    "type" : "shingle",
                    "max_shingle_size" : 3,
                    "filler_token" : ""
                 }
             }
        }
    }
}
```

### Movie v9 index definition

```
{
    "mappings": {
        "movie" : {
            "properties": {
                "actors" : {
                    "type" : "text",
                    "analyzer": "token_analyzer"
                },
                "director" : {
                    "type" : "text"
                },
                "genres" : {
                    "type" : "text"
                },
                "plot":{
                    "type" : "text",
                    "analyzer": "custom_plot_analyzer"
                },
                "plot-detailed" : {
                    "type" : "text",
                    "analyzer": "custom_plot_analyzer"
                },
                "popularity" : { "type" : "float" },
                "releaseDate" : { "type" : "date" },
                "runtime" : { "type" : "long" },
                "tagline" : {
                    "type" : "text"
                },
                "title" : {
                    "type" : "text"
                },
                "trailerThumbnailURL": {
                    "type": "keyword"
                },
                "trailerURL": {
                    "type":  "keyword"
                }
            }
        }
    },
    "settings": {
        "analysis": {
            "analyzer": {
                "custom_plot_analyzer": {
                    "type" : "custom",
                    "tokenizer" : "standard",
                    "filter" : [
                        "lowercase",
                        "asciifolding",
                        "stopword_filter",
                        "phrase_token_filter",
                        "trim",
                        "unique"
                    ]
                },
                "token_analyzer" : {
                    "type": "custom",
                    "tokenizer": "keyword",
                    "filter": [
                        "lowercase",
                        "asciifolding"
                    ]
                }
             },
             "filter": {
                 "stopword_filter" : {
                     "type" : "stop",
                     "stopwords": [ "and", "is", "the", "a", "are", "was", "an", "to", "such", "as", "there", "then", "these"]
                 },
                 "phrase_token_filter" : {
                    "type" : "shingle",
                    "max_shingle_size" : 3,
                    "filler_token" : ""
                 }
             }
        }
    }
}
```