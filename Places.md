# Places

## Roman provinces

Names of these provinces are values in the `Provincia` column in [the
site CSV
data](https://github.com/dkglab/fall-of-rome/tree/main/data/located-sites):

* Carthaginensis (1211)
* Baetica (1148)
* Tarraconensis (867)
* Lusitania (801)
* Gallaecia (426)
* Baleares (52)

* [Wikidata
  query](https://query.wikidata.org/#SELECT%20%3Fitem%20%3FitemLabel%20%3Fpleiades_id%0AWHERE%0A%7B%0A%20%20%3Fitem%0A%20%20%20%20wdt%3AP31%20%20%20wd%3AQ182547%20%3B%20%23%20instance%20of%20Roman%20Province%0A%20%20%20%20wdt%3AP131%2B%20wd%3AQ186513%20%3B%20%23%20located%20in%20Hispania%20%28possibly%20indirectly%29%0A%20%20%20%20wdt%3AP1705%20%3FitemLabel%20.%20%23%20use%20%22native%20label%22%20as%20label%0A%20%20OPTIONAL%20%7B%0A%20%20%20%20%3Fitem%20wdt%3AP1584%20%3Fpleiades_id%0A%20%20%7D%0A%7D)
  for Roman provinces in Hispania (does not include
  [Baleares](https://www.wikidata.org/wiki/Q3320446))

## Present-day administrative units in Iberia

Names of these units are values in the `Municipality` column in the site CSV data:

* Córdoba (84)
* Mérida (61)
* Tarragona (55)
* Málaga (49)
* Seville (48)
* Palma del Río (43)
* *missing municipality* (41)
* Alcalá de Henares (41)
* Écija (37)
* Carmona (36)
* *2,164 other municipalities* (4010)

* [Wikidata
  query](https://query.wikidata.org/#SELECT%20%3Fitem%20%3FitemLabel%0AWHERE%0A%7B%0A%20%20%3Fitem%20wdt%3AP31%20wd%3AQ2074737%20.%20%23%20municipalities%20of%20Spain%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22es%2Cmul%22.%20%7D%20%23%20Spanish%20labels%0A%7D%0AORDER%20BY%20%3FitemLabel)
  for municipalities of Spain
* [Wikidata
  query](https://query.wikidata.org/#SELECT%20%3Fitem%20%3FitemLabel%0AWHERE%0A%7B%0A%20%20%3Fitem%20wdt%3AP31%20wd%3AQ13217644%20.%20%23%20municipalities%20of%20Portugal%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22pt%2Cmul%22.%20%7D%20%23%20Portuguese%20labels%0A%7D%0AORDER%20BY%20%3FitemLabel)
  for municipalities of Portugal

## Analytic regions

Names of these regions are values in the `New Regions` column in the site CSV data:

* North Meseta (453)
* Ebro Valley (428)
* South Meseta (410)
* Atlantic Façade (349)
* Valencian Coast (348)
* Strait of Gibraltar (341)
* Coastal Tarraconensis (333)
* Greater Emerita (328)
* Hispalis (319)
* Carthaginensis Coast (279)
* Upper Guadalquivir (251)
* Middle Guadalquivir (220)
* Northern Façade (204)
* South Lusitania (137)
* Balearics (67)
* Carthaginensis coast (29)
* Tarraconensis Coast (5)
* Northern Coast (2)
* Northern façade (1)
* Tarraconensis coast (1)
