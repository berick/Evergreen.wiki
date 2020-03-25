# Evergreen / Elasticsearch Integration Notes

## Indexing Essentials

### Analyzers and Normalizers
- Language analyzers
  - stemming
- Asciifolding
  - mapping 'GrandPré' to 'GrandPre'
- Lowercase
- "stripdots"
  - R.E.M. => REM
- "spacedots"
  - R.E.M. => R E M

### Two Primary Index Types

#### Text Indexes

##### Analysis
- Language
- Asciifolding
- "stripdots"
- "spacedots"

##### Catalog Uses
- Contains
- Does not contain 
- Contains Phrase
- MARC value

#### Term Indexes

Precise values with limited analysis / normalization.

##### Analysis
- Lowercase normalization only

##### Catalog Uses
- Matches Exactly
- Starts With
- MARC tag / subfield
- All Filters

### Index Example: Title and Title Proper

- title
  - term index
- title.text
  - text with language analysis
- title.text_folded
  - text index with asciifolding
- title.text_stripdots
  - text index with 'stripdots' normalizer
- title.text_spacedots
  - text index with 'spacedots' normalizer
- title.text\\*
  - all text variations
- title|proper
- title|proper.text
- title|proper.text_folded
- title|proper.text_stripdots
- title|proper.text_spacedots
- title|proper.text\\*
  - all text variations

### Complex (Hand-Coded) Search Examples

- harry potter
  - defautls to 'keyword.text' search.
- title|proper.text\\*:piano
- author.text\\*:GrandPré
- au:Janelle Monáe
- au:((johann brahms) OR (wolfgang mozart))
- su:history
- author:\*owlin\*
  - term search with wildcard
- mattype:h

## Possible Enhancements
- Create strict (term) and non-strict (text) versions of search types.
  - E.g. Contains (text) and Contains (term)
- More expressive MARC searches (starts with, etc.)
- Spelling suggestions
- Search highlighting
- Synonyms

## Implementation Needs
- Examples of trouble searches
- Staff-only requirements
- List of "hand coded" searches that must be supported
  - identifier|publisher:foo 
  - item_type(a)
- More details on desired MARC searches
- Specific keyword fields vs keyword blob
- Specific (e.g.) title fields vs title blob
  - 'blob' meaning index the same values, but lump them all under 'title' instead of having title|proper, title|maintitle, etc.

## Useful Tricks
```sh
sudo apt install jq
BIB_INDEX="bib-search-1" # change to suit

curl -s http://localhost:9200/$BIB_INDEX/_doc/307455 | jq -C . | less -R

curl -s http://localhost:9200/$BIB_INDEX/_count | jq -C . | less -R

curl -s http://localhost:9200/$BIB_INDEX/_search?q=title.text\\*:potter | jq -C . | less -R

curl -s "http://localhost:9200/$BIB_INDEX/_search?q=au:(mozart%20OR%20bach)" | jq -C . | less -R

curl -X POST http://localhost:9200/$BIB_INDEX/_search -H 'Content-Type: application/json' -d'{"suggest": {"text": "redy player one", "my-suggest-1": {"term" : {"field" : "title"}}}}'

```


