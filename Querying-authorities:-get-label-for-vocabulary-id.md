The app provides a central endpoint for most vocabularies used by BPLDC to retrieve the label for a term if the  id from the source authority is passed. In some cases, these can either be retrieved from the [LD4L-Labs cache](http://services.ld4l.org/ld4l_services/index.jsp) or directly from the vocabulary host itself.

(_Further testing needed on which source is faster._)

In all cases (except `LCTGM` and Getty "direct" queries see below), this will return something like:
```json
{
  "uri":"http://id.loc.gov/authorities/names/n2011184651",
  "id":"n 2011184651",
  "label":[
    "United States. Veterans Administration. Central Office. Office of Dentistry"
  ]
}
```

### AAT
source | URL pattern
-------|-----------
direct | `/qa/show/getty/aat/:id`
LD4L cache | `"/qa/fetch/linked_data/getty_aat_ld4l_cache?uri=http%3A%2F%2Fvocab%2Egetty%2Eedu%2Faat%2F#{:id}"`

### GeoNames
source | URL pattern
-------|-----------
direct | Use [Geomash API](https://github.com/boston-library/bpldc_authority_api/wiki/Geomash-API) OR `qa/fetch/linked_data/geonames_direct?uri=https%3A%2F%2Fsws%2Egeonames%2Eorg%2F#{:id}%2F` (may also use `qa/show/geonames/:id`, though the data structure returned does not example above)
LD4L cache | `"/qa/fetch/linked_data/geonames_ld4l_cache?uri=http%3A%2F%2Fsws%2Egeonames%2Eorg%2F#{:id}%2F"`

### ISO639-2
source | URL pattern
-------|-----------
direct | n/a (these are pre-populated in BPLDC apps using the [BPLDC Nomenclature API](https://github.com/boston-library/bpldc_authority_api/wiki/Nomenclature-controlled-values))

### LCGFT
source | URL pattern
-------|-----------
direct | `/qa/show/linked_data/loc/genre/:id`
LD4L cache | `"/qa/fetch/linked_data/locgenres_ld4l_cache?uri=http%3A%2F%2Fid%2Eloc%2Egov%2Fauthorities%2FgenreForms%2F#{:id}"`

### LCSH

source | URL pattern
-------|-----------
direct | `/qa/show/linked_data/loc/subjects/:id`
LD4L cache | `"/qa/fetch/linked_data/locsubjects_ld4l_cache?uri=http%3A%2F%2Fid%2Eloc%2Egov%2Fauthorities%2Fsubjects%2F#{:id}"`

### LCTGM
This one is different due to the fact that Questioning Authority [does not support](https://github.com/samvera/questioning_authority/wiki/Connecting-to-Library-of-Congress-%28LOC%29#accessing-via-qa) fetching term data by id for LoC _vocabularies_ (data sources with `id.loc.gov/vocabulary` URLs as opposed to `id.loc.gov/authority`). This is not a simple QA config issue, but rather also a problem with how LoC returns data in N3 format for vocabulary terms.

source | URL pattern
-------|-----------
direct | `"/qa/search/loc/graphicMaterials?q=#{:id}"`

Example of data returned:
```json
[
  {
    "id":"info:lc/vocabulary/graphicMaterials/tgm007721",
    "label":"Photographs"
  }
]
```

### Homosaurus
source | URL pattern
-------|-----------
direct | `/qa/show/linked_data/homosaurus_direct/:id`
LD4L cache | n/a

### NAF
source | URL pattern
-------|-----------
direct | `/qa/show/linked_data/loc/names/:id`
LD4L cache | `"/qa/fetch/linked_data/locnames_ld4l_cache?uri=http%3A%2F%2Fid%2Eloc%2Egov%2Fauthorities%2Fnames%2F#{:id}"`

### Relators
source | URL pattern
-------|-----------
direct | n/a (these are pre-populated in BPLDC apps using the [BPLDC Nomenclature API](https://github.com/boston-library/bpldc_authority_api/wiki/Nomenclature-controlled-values))

### ResourceTypes
source | URL pattern
-------|-----------
direct | n/a (these are pre-populated in BPLDC apps using the [BPLDC Nomenclature API](https://github.com/boston-library/bpldc_authority_api/wiki/Nomenclature-controlled-values))

### TGN
source | URL pattern
-------|-----------
direct | use [Geomash API](https://github.com/boston-library/bpldc_authority_api/wiki/Geomash-API)
LD4L cache | `"/qa/fetch/linked_data/getty_tgn_ld4l_cache?uri=http%3A%2F%2Fvocab%2Egetty%2Eedu%2Ftgn%2F#{:id}"`

### ULAN
source | URL pattern
-------|-----------
direct | `/qa/show/getty/ulan/:id`
LD4L cache | `"/qa/fetch/linked_data/getty_ulan_ld4l_cache?uri=http%3A%2F%2Fvocab%2Egetty%2Eedu%2Fulan%2F#{:id}"`