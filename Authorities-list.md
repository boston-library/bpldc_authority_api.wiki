The endpoints below return information about authorities used in BPLDC descriptive metadata, including name, base URL, and code.

path | returns
-------|-----------
`/bpldc/authorities` | All supported authorities (`Curator::ControlledTerms::Authority`).
`/bpldc/authorities/subjects` | All supported subject authorities.
`/bpldc/authorities/genres` | All supported genre authorities.
`/bpldc/authorities/names` | All supported name authorities.
`/bpldc/authorities/geographics` | All supported geographic authorities.

**Example of data returned:**
```json
[
  {
    "name":"Art and Architecture Thesaurus",
    "code":"aat",
    "base_url":"http://vocab.getty.edu/aat"
  },
  {
    "name":"GeoNames",
    "code":"geonames",
    "base_url":"http://sws.geonames.org"
  }
]
```
