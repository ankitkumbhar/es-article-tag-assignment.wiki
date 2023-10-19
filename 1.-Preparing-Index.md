## Prepare index for article tag assignment

```json
PUT new-article
{
  "mappings": {
    "properties": {
      "article_url": {
        "type": "text"
      },
      "authors": {
        "type": "nested",
        "properties": {
          "email": {
            "type": "keyword"
          },
          "designation": {
            "type": "keyword"
          },
          "id": {
            "type": "integer"
          },
          "name": {
            "type": "text"
          },
          "photo": {
            "type": "text"
          }
        }
      },
      "body_en": {
        "type": "text"
      },
      "content_preview": {
        "type": "text"
      },
      "copyright": {
        "type": "text"
      },
      "display_headline": {
        "type": "text"
      },
      "document_id": {
        "type": "text"
      },
      "expiry_date": {
        "type": "date"
      },
      "headling_en": {
        "type": "text"
      },
      "images": {
        "type": "nested",
        "properties": {
          "caption": {
            "type": "text"
          },
          "filename": {
            "type": "text"
          },
          "height": {
            "type": "integer"
          },
          "width": {
            "type": "integer"
          },
          "id": {
            "type": "integer"
          },
          "large": {
            "type": "text"
          },
          "medium": {
            "type": "text"
          },
          "thumbnail": {
            "type": "text"
          },
          "mob_large": {
            "type": "text"
          },
          "mob_square": {
            "type": "text"
          },
          "mob_portrait": {
            "type": "text"
          },
          "web_large": {
            "type": "text"
          },
          "web_xlarge": {
            "type": "text"
          }
        }
      },
      "publication": {
        "type": "keyword"
      },
      "publication_date": {
        "type": "date"
      },
      "tags": {
        "type": "nested",
        "properties": {
          "id": {
            "type": "integer"
          },
          "name": {
            "type": "keyword"
          }
        }
      },
      "update_date": {
        "type": "date"
      }
    }
  },
  "settings": {
    "analysis": {
      "analyzer": {
        "my_analyzer":{
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "stop", "my_stemmer"],
          "char_filter": ["html_strip"]
        }
      },
      "filter": {
        "my_stemmer":{
          "type": "stemmer",
          "name": "english"
        }
      }
    }
  }
}
```

## Version 2: 
### Changes: 
- Make only required/few fields searchable.
- Added new custom analyzer for tag name field.
```
PUT new-article
{
  "mappings": {
    "properties": {
      "article_url": {
        "type": "text",
        "index": false,
        "analyzer": "my_analyzer"
      },
      "authors": {
        "type": "nested",
        "properties": {
          "email": {
            "type": "keyword"
          },
          "designation": {
            "type": "keyword"
          },
          "id": {
            "type": "integer"
          },
          "name": {
            "type": "text"
          },
          "photo": {
            "type": "text",
            "index": false
          }
        }
      },
      "body_en": {
        "type": "text",
        "analyzer": "my_analyzer"
      },
      "content_preview": {
        "type": "text",
        "analyzer": "my_analyzer"
      },
      "copyright": {
        "type": "text",
        "index": false
      },
      "display_headline": {
        "type": "text",
        "analyzer": "my_analyzer"
      },
      "document_id": {
        "type": "text"
      },
      "expiry_date": {
        "type": "date"
      },
      "headling_en": {
        "type": "text",
        "analyzer": "my_analyzer"
      },
      "images": {
        "type": "nested",
        "properties": {
          "caption": {
            "type": "text"
          },
          "filename": {
            "type": "text"
          },
          "height": {
            "type": "integer",
            "index": false
          },
          "width": {
            "type": "integer",
            "index": false
          },
          "id": {
            "type": "integer"
          },
          "large": {
            "type": "text",
            "index": false
          },
          "medium": {
            "type": "text",
            "index": false
          },
          "thumbnail": {
            "type": "text",
            "index": false
          },
          "mob_large": {
            "type": "text",
            "index": false
          },
          "mob_square": {
            "type": "text",
            "index": false
          },
          "mob_portrait": {
            "type": "text",
            "index": false
          },
          "web_large": {
            "type": "text",
            "index": false
          },
          "web_xlarge": {
            "type": "text",
            "index": false
          }
        }
      },
      "publication": {
        "type": "keyword"
      },
      "publication_date": {
        "type": "date"
      },
      "tags": {
        "type": "nested",
        "properties": {
          "id": {
            "type": "integer"
          },
          "name": {
            "type": "text",
            "analyzer": "lowercase_analyzer"
          }
        }
      },
      "update_date": {
        "type": "date"
      }
    }
  },
  "settings": {
    "analysis": {
      "analyzer": {
        "my_analyzer":{
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "stop", "my_stemmer"],
          "char_filter": ["html_strip"]
        },
        "lowercase_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase"]
        }
      },
      "filter": {
        "my_stemmer":{
          "type": "stemmer",
          "name": "english"
        }
      }
    }
  }
}
```