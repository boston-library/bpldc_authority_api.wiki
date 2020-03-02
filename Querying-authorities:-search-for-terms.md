This app provides a central endpoint to search most vocabularies used by BPLDC for matching terms based on a supplied keyword string. In some cases, these can either be retrieved from the [LD4L-Labs cache](http://services.ld4l.org/ld4l_services/index.jsp) or directly from the vocabulary host itself.

(_Further testing needed on which source is faster._)
(_Further testing needed on search behavior for LC direct vs. LD4L cache, in terms of passing partial keyword searches._)

For AAT, GeoNames, TGN, and the LD4L cache of LoC authorities, the data returned looks like:
```json
[
  {
    "uri":"http://vocab.getty.edu/ulan/500308857",
    "id":"500308857",
    "label":"University of Washington"
  },
  {
    "uri":"http://vocab.getty.edu/ulan/500024881",
    "id":"500024881",
    "label":"Blanchard, Washington"
  }
]
```

For LoC direct authorities, the data returned looks like:
```json
[
  {
    "id":"info:lc/vocabulary/iso639-2/eng",
    "label":"English"},
  {
    "id":"info:lc/vocabulary/iso639-2/enm",
    "label":"English, Middle (1100-1500)"
  }
]
```

### AAT
source | URL pattern
-------|-----------
LD4L cache | `"/authorities/search/linked_data/getty_aat_ld4l_cache?maxRecords=5&q=#{:search_string}"`

### GeoNames
source | URL pattern
-------|-----------
direct | `"/authorities/search/linked_data/geonames_direct?maxRecords=5&q=#{:search_string}"`
LD4L cache | `"/authorities/search/linked_data/geonames_ld4l_cache?maxRecords=5&context=true&q=#{:search_string}"`

### ISO639-2
(Searching may not be needed, as these values are pre-populated in BPLDC apps using the [BPLDC Nomenclature API](https://github.com/boston-library/bpldc_authority_api/wiki/Nomenclature-controlled-values))

source | URL pattern
-------|-----------
direct | `/authorities/search/loc/iso639-2?q=#{:search_string}`

### LCGFT
source | URL pattern
-------|-----------
direct | `/authorities/search/loc/genreForms?q=#{:search_string}`
LD4L cache | `"/authorities/search/linked_data/locgenres_ld4l_cache?maxRecords=5&context=true&q=#{:search_string}"`

### LCSH

source | URL pattern
-------|-----------
direct | `/authorities/search/loc/subjects?q=#{:search_string}`
LD4L cache | `"/authorities/search/linked_data/locsubjects_ld4l_cache?maxRecords=5&context=true&q=#{:search_string}"`

### LCTGM
source | URL pattern
-------|-----------
direct | `/authorities/search/loc/graphicMaterials?q=#{:search_string}`


### NAF
source | URL pattern
-------|-----------
direct | `/authorities/search/loc/names?q=#{:search_string}`
LD4L cache | `"/authorities/search/linked_data/locnames_ld4l_cache?maxRecords=5&context=true&q=#{:search_string}"`

### Relators
(Searching may not be needed, as these values are pre-populated in BPLDC apps using the [BPLDC Nomenclature API](https://github.com/boston-library/bpldc_authority_api/wiki/Nomenclature-controlled-values))

source | URL pattern
-------|-----------
direct | `/authorities/search/loc/relators?q=#{:search_string}`

### ResourceTypes
(Searching may not be needed, as these values are pre-populated in BPLDC apps using the [BPLDC Nomenclature API](https://github.com/boston-library/bpldc_authority_api/wiki/Nomenclature-controlled-values))

source | URL pattern
-------|-----------
direct | n/a

### TGN
source | URL pattern
-------|-----------
LD4L cache | `"/authorities/search/linked_data/getty_tgn_ld4l_cache?maxRecords=5&context=true&q=#{:search_string}"`

### ULAN
source | URL pattern
-------|-----------
LD4L cache | `"/authorities/search/linked_data/getty_ulan_ld4l_cache?maxRecords=5&q=#{:search_string}"`