Several of the fields in BPLDC MODS records (`<resourceType>`, `<genre type="basic">`, etc.) require a value drawn from a controlled list of values. The endpoints below provide all possible values for each field, including label, id from the source authority, and authority code.

These endpoints provide a local source for the data that has been standardized and cached for easy consumption by BPLDC applications to seed a database table or constant.

path | returns
-------|-----------
`/bpldc/resource_types` | All supported values for `Curator::ControlledTerms::ResourceType`; from [Resource Types Scheme](http://id.loc.gov/vocabulary/resourceTypes).
`/bpldc/basic_genres` | All supported values for `Curator::ControlledTerms::Genre` (where `basic: true`); from [Thesaurus for Graphic Materials](http://id.loc.gov/vocabulary/graphicMaterials), and [Genre/Form Terms](http://id.loc.gov/authorities/genreForms).
`/bpldc/roles` | All supported values for `Curator::ControlledTerms::Role`; from [MARC Relators Scheme](http://id.loc.gov/vocabulary/relators).
`/bpldc/languages` | All supported values for `Curator::ControlledTerms::Language`; drawn from [ISO639-2 Languages](http://id.loc.gov/vocabulary/iso639-2).
`/bpldc/licenses` | All supported values for `Curator::ControlledTerms::License`; mix of local and [Creative Commons](https://creativecommons.org/licenses/).
`/bpldc/rights_statements` | All supported values for `Curator::ControlledTerms::RightsStatement`; from [rightsstatements.org](https://rightsstatements.org/).


**Example of data returned:** (except `/bpldc/licenses`)
```json
[
  {
    "label":"Albums (Books)",
    "id_from_auth":"tgm000229",
    "authority_code":"gmgpc"},
  {
    "label":"Correspondence",
    "id_from_auth":"tgm002590",
    "authority_code":"lctgm"
  }
]
```

**Example of data returned:** (`/bpldc/licenses` only)
```json
[
  {
    "label":"This work is in the public domain under a Creative Commons No Rights Reserved License (CC0)."
  },
  {
    "label":"This work is licensed for use under a Creative Commons Attribution License (CC BY).",
    "uri":"https://creativecommons.org/licenses/by/4.0"
  }
]
```