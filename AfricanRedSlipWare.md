# African Red Slip Ware

The most common late Roman fine ware. African Red Slip Ware (ARS)
becomes significantly rarer after ca. 425, after which point its
distribution stabilizes at a lower level until a second diminution in
the second half of the sixth century. Production of local Spanish fine
wares ceases by ca. 500, showing that the diminution and, in many
places, disappearance of ARS was not due to, or associated with, a
substitution of analogous Spanish products.

* [African Red Slip
  Ware](https://en.wikipedia.org/wiki/African_red_slip_ware) at
  Wikipedia
* [List of common forms of African red slip
  ware](https://en.wikipedia.org/wiki/List_of_common_forms_of_African_red_slip_ware) at
  Wikipedia
* [North African red-slipped
  ware](https://potsherd.net/atlas/Ware/NARS) at Potsherd
* [African Red Slip
  ware](https://www.levantineceramics.org/wares/466-african-red-slip-ware-ars)
  at the Levantine Ceramics Project
* [African
  Red-Slip](https://classics.uc.edu/troy/grbpottery/html/ars.html) in
  *Greek, Roman and Byzantine Pottery at Ilion (Troia)*
* [ARS3D](https://ars3d.rgzm.de) high-res 3D scans of ARS artifacts
* [Wikidata query](https://query.wikidata.org/#SELECT%20%3Fitem%20%3FitemLabel%0AWHERE%0A%7B%0A%20%20%3Fitem%0A%20%20%20%20wdt%3AP31%20%20wd%3AQ109532996%20%3B%20%23%20instance%20of%20typology%20item%0A%20%20%20%20wdt%3AP361%20wd%3AQ50262763%20%20%3B%20%23%20part%20of%20Late%20Roman%20Pottery%0A%20%20%20%20wdt%3AP170%20wd%3AQ1702051%20%20%20.%20%23%20creator%20is%20John%20W.%20Hayes%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22%5BAUTO_LANGUAGE%5D%2Cen%22.%20%7D%0A%7D%0AORDER%20BY%20%3FitemLabel) for ARS form types as defined by Hayes

## ckrichar update (5/2/25): 
### Notes
* The current ceramic types taxonomy is constructed from Hayes' [_Late Roman Pottery_ (1971)](https://catalog.lib.unc.edu/catalog/UNCb1191477). 
* Hayes defined additional forms in a [later supplement (1980)](https://catalog.lib.unc.edu/catalog/UNCb1810380), which was not used for the current taxonomy.
* The ceramic-types csv contains redundant columns for ARS Groups and Import Horizons. This is so that a single form can be related to multiple groups and import horizons, though all relations are via skos:broader.
* The ceramic-types csv contains three columns with data pertaining to the dating of forms. Start_Date and End_Date are sourced from the above Wikipedia list. Suggested_dating is the verbatim dating suggestion from Hayes (1971). According to Henry, the dates in Wikipedia are regarded as more accurate by consensus, but they are only available for a few forms. 

### Future work
* Expand the taxonomy to include more of Henry's data from the Datable Ceramics Database
* Find authoritative dating information for numeric date ranges 
* There is an issue when navigating from a ceramic type page to its associate import horizon. Because of how the links are constructed, it tries to access a page with the name of the import horizon in /ceramic-types/ rather than in /import-horizons/ . This could be fixed through conditional logic (if the target is an import horizon, use ../import-horizon/ instead) or by using a different property to relate import horizons, so that they do not populate the same broader_URIs list as ceramic types and ceramic classes. 