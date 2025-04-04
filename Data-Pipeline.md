```mermaid
flowchart TD
    CSV["Comma-separated values"]
    GJ["GeoJSON shape files"]
    SC["SPARQL CONSTRUCT using SPARQL Anything"]
    RG["RDF graph"]
    CT["Count resources using SPARQL"]
    SH["Validation using SHACL"]
    IN["Inference"]
    RDS["RDF dataset"]
    SN["SPARQL SELECT using Snowman"]
    HTML["Browsable HTML knowledge graph"]
    MAP["Dynamic map visualization"]

    CSV --> SC
    GJ --> SC
    SC --> RG
    RG --> CT
    CT --> SH
    SH --> IN
    IN --> RDS
    RDS --> SN
    SN --> HTML
    RDS --> MAP
    HTML --> MAP
```