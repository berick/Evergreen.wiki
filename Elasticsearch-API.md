# Elasticsearch API with Examples

## API Structure

* Service: open-ils.search
* Method for patrons: open-ils.search.elastic.bib_search
* Method for staff: open-ils.search.elastic.bib_search.staff
* 1st Parameter: An Elasticsearch query as JSON.  
  * See https://www.elastic.co/guide/en/elasticsearch/reference/6.8/query-dsl.html
* 2nd Parameter: An optional library filter clause using a library's org unit ID.
  * This determines whether to show all results in the consortium or just those for a specific branch/system.
  * E.g. `{"search_org":1492}`

## Query Example

This query searches for records whose title contains the words "true" and "crime", limited to records that have a "mattype" value of "a" (Book at KCLS) and sorts the results by publication date descending.  A secondary sort is added for consistent results for records that share a pub date.  The results are limited to 10, starting at offset 0.

```json
{
  "size":10,
  "from":0,
  "sort":[
    {"pubdate":"desc"},
    {"id":"desc"}
  ],
  "query":{
    "bool":{
      "must":{
        "multi_match":{
          "query":"true crime",
          "fields":["title.text*"],
          "operator":"and",
          "type":"most_fields"
        }
      },
      "filter":{
        "term":{"mattype":"a"}
      }
    }
  }
}
```

## Query Example 2

This query searches for records whose title starts with "harry potter" and whose author contains the word "rowling".  The records are sorted by highest match score.

```json
{
  "size":10,
  "from":0,
  "sort":[
    {"_score":"desc"},
    {"id":"desc"}
  ],
  "query":{
    "bool":{
      "must":[
        {"prefix":{"title":"harry potter"}},
        {
          "multi_match":{
            "query":"rowling",
            "fields":["author.text*"],
            "operator":"and",
            "type":"most_fields"
          }
        }
      ]
    }
  }
}
```

## Full Text Indexes

These should be used in most scenarios.

* keyword.text*
* title.text*
* author.text*
* subject.text*
* series.text*

## Elasticsearch "keyword" (i.e. literal match) indexes.

* title
* author
* subject
* series

There's no general "keyword" literal match since it makes no sense.

## Sub-indexes

More specific data can be retrieved from sub-indexes.  For example, you can do a literal value ISBN with the "identifier|isbn" index.

## Filter Options (at KCLS at time of writing)

* mattype (similar to search_format / KCLS specific)                                                                       
* audience                                                                       
* bib_level                                                                      
* date1                                                                          
* date2                                                                          
* item_form                                                                      
* item_lang                                                                      
* item_type                                                                      
* lit_form                                                                       
* search_format                                                                  
* sr_format                                                                      
* vr_format 

## Gateway Example

https://evgcatalog.kcls.org/osrf-gateway-v1?service=open-ils.search&method=open-ils.search.elastic.bib_search&param={%22size%22:10,%22from%22:0,%22sort%22:[{%22pubdate%22:%22desc%22},{%22id%22:%22desc%22}],%22query%22:{%22bool%22:{%22must%22:{%22multi_match%22:{%22query%22:%22true%20crime%22,%22fields%22:[%22title.text*%22],%22operator%22:%22and%22,%22type%22:%22most_fields%22}},%22filter%22:{%22term%22:{%22mattype%22:%22a%22}}}}}


