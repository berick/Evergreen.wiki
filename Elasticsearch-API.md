# Elasticsearch API with Examples

## API Structure

Service: open-ils.search
Method for patrons: open-ils.search.elastic.bib_search
Method for staff: open-ils.search.elastic.bib_search.staff
1st Parameter: An Elasticsearch query as JSON.  See https://www.elastic.co/guide/en/elasticsearch/reference/6.8/query-dsl.html


## Gateway Example

https://evgcatalog.kcls.org/osrf-gateway-v1?service=open-ils.search&method=open-ils.search.elastic.bib_search&param={%22size%22:10,%22from%22:0,%22sort%22:[{%22pubdate%22:%22desc%22},{%22id%22:%22desc%22}],%22query%22:{%22bool%22:{%22must%22:{%22multi_match%22:{%22query%22:%22true%20crime%22,%22fields%22:[%22title.text*%22],%22operator%22:%22and%22,%22type%22:%22most_fields%22}},%22filter%22:{%22term%22:{%22mattype%22:%22a%22}}}}}


