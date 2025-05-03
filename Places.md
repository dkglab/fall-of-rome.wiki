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

[Wikidata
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

[Wikidata
  query](https://query.wikidata.org/#SELECT%20%3Fitem%20%3FitemLabel%0AWHERE%0A%7B%0A%20%20%3Fitem%20wdt%3AP31%20wd%3AQ2074737%20.%20%23%20municipalities%20of%20Spain%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22es%2Cmul%22.%20%7D%20%23%20Spanish%20labels%0A%7D%0AORDER%20BY%20%3FitemLabel)
  for the municipalities of Spain

[Wikidata
  query](https://query.wikidata.org/#SELECT%20%3Fitem%20%3FitemLabel%0AWHERE%0A%7B%0A%20%20%3Fitem%20wdt%3AP31%20wd%3AQ13217644%20.%20%23%20municipalities%20of%20Portugal%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22pt%2Cmul%22.%20%7D%20%23%20Portuguese%20labels%0A%7D%0AORDER%20BY%20%3FitemLabel)
  for the municipalities of Portugal


### Building digital gazetteers through [entity reconciliation in OpenRefine](https://openrefine.org/docs/manual/reconciling). 

One of the most perplexing challenges encountered in this aspect of the project was dealing with entities in the source data  (provided by Dr. Gruber) within the municipalities column that did not correspond to true municipalities. Out of 1,836 unique municipalities entities in the dataset, over 530 were non-municipality-place entities. These varied widely and included human settlements, civil parishes, cities, electoral districts, historical neighborhoods, towns, historical regions, former provinces, localities, concejo (the Spanish word for council), heritage sites, villages, and more. To preserve the integrity of the source data, these were reconciled with Wikidata, [Virtual International Authority Files (VIAF)](https://viaf.org/en), and GeoNames they were using OpenRefine. In the future, it might be beneficial to rename the "municipality" column to reflect the presence of non-municipality entities.

While entities from [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page) generally aligned well with the source data, there were a considerable number of false matches arising from the occurrence of identical Spanish place names in other countries, particularly in former Spanish colonies like Mexico, Brazil and the Philippines. This issue of duplicate toponyms necessitated manual inspection and matching. Additionally, the source data featured exonyms and variant spellings of place names, which also required manual matching, often utilizing archeological site geocoordinates for disambiguation. 

[GeoNames](https://www.geonames.org/) was anticipated to be an excellent reconciliation source. However, due to the presence of varying levels of administrative divisions in the data, there was a fair bit of manual matching to do. In the case of [Spanish](https://www.geonames.org/search.html?q=ADM2&country=ES) and [Portuguese municipalities](https://www.geonames.org/search.html?q=ADM2&country=PT), all are classified as ADM2 (second-order administrative division) in GeoNames. The VIAF matching process (using the Geographic Names Authority File) was aided by using Wikidata IDs matched in the first reconciliation step, allowed for a more streamlined process as the reconciliation process. Despite this, the method was more prone to errors compared to the other two data sources (i.e., Wikidata and GeoNames) and ultimately was the least successful of the three. 

#### Extracting Description from Wikidata 
Most Wikidata entities have a description field—a short, descriptive phrase, as shown below, that clarifies what the item is. We wanted to display this on each municipality page, so we explored two different approaches for extracting the description field.

<img src="https://github.com/user-attachments/assets/37647ca6-e0fc-4a5a-ae8f-0564ac2e74c0" width="600">

1. Direct API Requests with JSON Parsing

The more effective approach involved using the Wikidata API (wbgetentities) to retrieve structured data in JSON format. This method returned the full entity metadata, including the description field, along with labels and aliases for a given Qid. I used scripts to parse these JSON responses and extract the relevant descriptions for use in the gazetteer. This was particularly useful for enhancing human readability and aiding manual review during reconciliation.

Using the GREL (General Refine Expression Language)
'https://www.wikidata.org/w/api.php?action=wbgetentities&props=descriptions&languages=en&ids=' + value + '&format=json' 

<img src="https://github.com/user-attachments/assets/a224b87d-e32d-45cb-8893-5161202dbb9e" width="600">

And extracted the description using row.cells["description_json"].value.parseJson().entities[row.cells["municipality_wiki_id"].value].descriptions.en.value

2. Wikidata Query Service (SPARQL) is a better option (Recommended by Prof. Shaw)

[Directly, filtering by language if necessary](https://query.wikidata.org/#PREFIX%20rdfs%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX%20schema%3A%20%3Chttp%3A%2F%2Fschema.org%2F%3E%0A%0ASELECT%20%3Fitem%20%3FitemLabel%20%3FitemDescription%0AWHERE%0A%7B%0A%20%20wd%3AQ52636%20rdfs%3Alabel%20%3FitemLabel%20%3B%20schema%3Adescription%20%3FitemDescription%20.%0A%20%20FILTER%28LANG%28%3FitemLabel%29%20%3D%20%22en%22%29%0A%20%20FILTER%28LANG%28%3FitemDescription%29%20%3D%20%22en%22%29%0A%7D)

<img src="https://github.com/user-attachments/assets/80f760f6-a95b-4207-a966-06e74bd71b06" width="600">

Or [Using the label service:](https://query.wikidata.org/#SELECT%20%3Fitem%20%3FitemLabel%20%3FitemDescription%0AWHERE%0A%7B%0A%20%20BIND%20%28wd%3AQ52636%20AS%20%3Fitem%29%0A%20%20%23%20Get%20the%20default%20label%20and%20desc%20for%20all%20languages%2C%20then%20English%20as%20fallback%20%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22mul%2Cen%22.%20%7D%0A%7D)

<img src="https://github.com/user-attachments/assets/1fe62b01-3c73-4a67-8bef-63e4ad10adcf" width="600">

#### Present-day geometries with geoBoundaries

Currently, we are using geoJSON files courtesy of [geoBoundaries](https://www.geoboundaries.org/) to define the polygons on a map for each present-day administrative region. However, there have been some challenges in using these geometries. There are no independent IDs in the data, meaning that the polygons need to be matched by name. There is also inconsistent use of diacritics in the names themselves -- the files for Spanish regions use them while the files for Portuguese regions do not. geoJSON also does not work well with SPARQL currently, so the files have to be translated to the WKTliteral format. 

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

## Future work
- Programmatically creating snapshots of the geometry of each place in order to display a map image of each region on its page. 
