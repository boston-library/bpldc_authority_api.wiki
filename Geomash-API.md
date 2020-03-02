The endpoints below return data supplied by [Geomash](https://github.com/samvera-labs/geomash/), a geographic parsing library. Rather than requiring this gem in multiple projects, we can use this API to supply structured geographic data to BPLDC applications on-demand without the need to maintain an additional dependency.

path | returns
-------|-----------
`/geomash/tgn/:id` | Comprehensive data for [TGN](http://vocab.getty.edu/tgn) vocabulary terms, including preferred label, coordinates, and parent hierarchy.
`/geomash/geonames/:id` | Comprehensive data for [GeoNames](https://www.geonames.org/) vocabulary terms, including preferred label, coordinates, bounding box, and parent hierarchy.
`/geomash/parse?term=:term` | Parses strings passed in the `term` param and returns structured geographic data, including TGN and GeoNames ids.
`/geomash/state_town_lookup?state_key=MA&term=:term` | When a valid Massachusetts city name (`term`) is passed, returns the corresponding TGN id.

**Examples of data returned:**

`/geomash/tgn/7013445`
```json
{
  "coords":{
    "latitude":"42.35",
    "longitude":"-71.05",
    "combined":"42.35,-71.05"
  },
  "hier_geo":{
    "city":"Boston",
    "continent":"North and Central America",
    "county":"Suffolk",
    "country":"United States",
    "state":"Massachusetts"
  }
}
```

`/geomash/geonames/7013445`
```json
{
  "coords":{
    "latitude":"6.35525",
    "longitude":"101.46014",
    "combined":"6.35525,101.46014",
    "box":{
      "west":"101.45109",
      "north":"6.36424",
      "east":"101.46919",
      "south":"6.34626"
    }
  },
  "hier_geo":{
    "area":"Earth",
    "cont":"Asia",
    "pcli":"Kingdom of Thailand",
    "adm1":"Changwat Narathiwat",
    "ppl":"Ban Ta Lo Sa"
  }
}
```

`/geomash/parse?term=Washington,+DC&parse_term=true`
```json
{
  "original_term":"Washington, DC",
  "standardized_term":"Washington, DC",
  "city_part":"Washington",
  "state_part":"District of Columbia",
  "country_part":"United States",
  "tgn":{
    "id":"7013962",
    "rdf":"http://vocab.getty.edu/tgn/7013962.rdf",
    "parse_depth":3,
    "original_string_differs":false
  },
  "geonames":{
    "id":"4140963",
    "rdf":"http://sws.geonames.org/4140963/about.rdf",
    "original_string_differs":false
  }
}
```

`/geomash/state_town_lookup?term=New Bedford&state_key=MA`
```json
{
  "tgn_id":"7014196"
}
```