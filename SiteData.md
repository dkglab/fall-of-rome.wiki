# Archaeological site data

A relational database of 4,833 [[archaeological sites|ArchaeologicalSite]].

See [/data/located-sites](https://github.com/dkglab/fall-of-rome/tree/main/data/located-sites) for CSV data
representing the [located sites](#location-data).

The data is quite heterogeneous.

## Type concept data

Each site is given a site type, such as “villa.”

There are also 30 broad classes of material culture such as coins or
ceramics. See [below](#material-culture-data).

## Location data

4,526 of these sites have locations associated with them.

Each located site is geolocated to at least the municipality in which
it is located. Approximately one third of sites are geolocated
exactly, while another third are located with greater specificity than
the municipality.

Each site belongs to a Roman province, as well as to one of 15 spatial
units created for this analysis.

## Material culture data

The presence, though generally not quantity, of different coins and
ceramic types at each site is noted. The level of detail varies:

* 1,378 sites record the presence of at least one coin
* 3,219 record the presence of at least one form of ceramic
  * Of these, 2,246 have fine ware ceramics from the “late Roman” period.
    * Of those, 1,620 have some form of [[AfricanRedSlipWare]] D (ARS-D)
      * For 252 of those, the specific form of ARS-D is not known

Because of vast number of coin and ceramic types found across the
peninsula over these centuries, most of the calculations based on the
database of sites do not analyze specific ceramic forms or coin
issues, but rather analyze the presence or non-presence of **30
different broader classes of coin or ceramic**.

For example, rather than treating the coins of each emperor in the
confused period ca. 234–284 separately, there is one binary for the
presence (or non-presence) of *any* coins from this period.

Similar categories include the major classes of fine ware, African
cookware, etc., as well as temporal horizons of materials circulating
at the same time (for example, African fine ware from the early fourth
century).

The presence of these broader classes is expressed in a binary system
(1 for presence, 0 for non-presence). They can be used to map the
distribution of a certain class of material culture in space, as well
as, in those cases (like the coins, or types of ARS, or ceramic import
horizons) when they represent a chronological sequence of find types,
to map shifting distributions over time.

## Future work
- Efficiency. This data pulls together a lot of different data from different parts of the knowledge graph (municipalities, site types, artifacts). Currently we don't have the labels for the site types -- once they were added in, the query took over half an hour to run.
- Relating artifact types to ceramic data. We currently have data for some types of ceramics, but not for every type of artifact. We would likely need to write a conditional that matches all the artifact types found at the site to the ceramic types we already have data for in order to not have these display twice.
- Matching geographic data. Many sites are missing a latitude and longitude, but even some sites with geographic points are not linked to a municipality or town. Since we have polygons for administrative regions, could we link sites whose geography falls within those regions to them?

## Unstructured data

Dr. Gruber used the notes section

* to track quantities of coins and ceramics at certain sites
* for quotations from field reports or other publications
* for his own short summary comments
* for material (often quantitative) that otherwise would not fit into
  the database structure

<!-- Local Variables: -->
<!-- jinx-local-words: "Gruber" -->
<!-- End: -->
