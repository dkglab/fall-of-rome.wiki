```mermaid
flowchart TD
    STCSV["Site types CSV"]
    click STCSV href "https://github.com/dkglab/fall-of-rome/tree/main/data/site-types"
    STQ["SPARQL CONSTRUCT query"]
    click STQ "https://github.com/dkglab/fall-of-rome/blob/main/queries/site-types.rq"
    STRDF["Site types concept scheme (SKOS/RDF)"]
    STN["Count concepts using SPARQL"]
    click STN "https://github.com/dkglab/fall-of-rome/blob/main/queries/count/site-types.rq"
    STSH["Validate concepts using SHACL"]
    click STSH "https://github.com/dkglab/fall-of-rome/blob/main/shapes/site-types.rq"

    CTCSV["Ceramic types CSV"]
    click CTCSV href "https://github.com/dkglab/fall-of-rome/tree/main/data/ceramic-types"
    CTQ["SPARQL CONSTRUCT query"]
    click CTQ "https://github.com/dkglab/fall-of-rome/blob/main/queries/ceramic-types.rq"
    CTRDF["Ceramic types concept scheme (SKOS/RDF)"]
    CTN["Count concepts using SPARQL"]
    click CTN "https://github.com/dkglab/fall-of-rome/blob/main/queries/count/ceramic-types.rq"

    RPCSV["Roman provinces CSV"]
    click RPCSV href "https://github.com/dkglab/fall-of-rome/tree/main/data/roman-provinces"
    RPGJ["Roman provinces GeoJSON"]
    click RPGJ href "https://github.com/dkglab/fall-of-rome/tree/main/data/roman-provinces"
    RPQ["SPARQL CONSTRUCT query"]
    click RPQ "https://github.com/dkglab/fall-of-rome/blob/main/queries/roman-provinces.rq"
    RPRDF["Roman provinces gazetteer (PNO/RDF)"]
    RPN["Count places using SPARQL"]
    click RPN "https://github.com/dkglab/fall-of-rome/blob/main/queries/count/roman-provinces.rq"

    MUCSV["Municipalities CSV"]
    click MUCSV href "https://github.com/dkglab/fall-of-rome/tree/main/data/municipalities"
    MUGJ["Municipalities GeoJSON"]
    click MUGJ href "https://github.com/dkglab/fall-of-rome/tree/main/data/municipalities"
    MUQ["SPARQL CONSTRUCT query"]
    click MUQ "https://github.com/dkglab/fall-of-rome/blob/main/queries/municipalities.rq"
    MURDF["Municipalities gazetteer (PNO/RDF)"]
    MUN["Count places using SPARQL"]
    click MUN "https://github.com/dkglab/fall-of-rome/blob/main/queries/count/municipalities.rq"

    ARCSV["Analytic regions CSV"]
    click ARCSV href "https://github.com/dkglab/fall-of-rome/tree/main/data/analytic-regions"
    ARGJ["Analytic regions GeoJSON"]
    click ARGJ href "https://github.com/dkglab/fall-of-rome/tree/main/data/analytic-regions"
    ARQ["SPARQL CONSTRUCT query"]
    click ARQ "https://github.com/dkglab/fall-of-rome/blob/main/queries/analytic-regions.rq"
    ARRDF["Analytic regions gazetteer (Geo/RDF)"]
    ARN["Count places using SPARQL"]
    click ARN "https://github.com/dkglab/fall-of-rome/blob/main/queries/count/analytic-regions.rq"

    CSV["Archaeological sites CSV"]
    click CSV href "https://github.com/dkglab/fall-of-rome/tree/main/data/located-sites"
    Q["SPARQL CONSTRUCT query"]
    click Q "https://github.com/dkglab/fall-of-rome/blob/main/queries/located-sites.rq"
    RDF["Archaeological sites RDF"]
    N["Count sites using SPARQL"]
    click N "https://github.com/dkglab/fall-of-rome/blob/main/queries/count/located-sites.rq"

    STCSV --> STQ --> STRDF --> STN
    STRDF --> STSH
    CTCSV --> CTQ --> CTRDF --> CTN
    RPCSV --> RPQ --> RPRDF --> RPN
    RPGJ --> RPQ
    MUCSV --> MUQ --> MURDF --> MUN
    MUGJ --> MUQ
    ARCSV --> ARQ --> ARRDF --> ARN
    ARGJ --> ARQ
    CSV --> Q --> RDF --> N
    STRDF --> Q
    MURDF --> Q

    %% CT["Count resources using SPARQL"]
    %% SH["Validation using SHACL"]
    %% IN["Inference"]
    %% RDS["RDF dataset"]
    %% SN["SPARQL SELECT using Snowman"]
    %% HTML["Browsable HTML knowledge graph"]
    %% MAP["Dynamic map visualization"]

    %% CSV --> SC
    %% GJ --> SC
    %% SC --> RG
    %% RG --> CT
    %% CT --> SH
    %% SH --> IN
    %% IN --> RDS
    %% RDS --> SN
    %% SN --> HTML
    %% RDS --> MAP
    %% HTML --> MAP
```