```mermaid
flowchart TD
    CTCSV["Ceramic types CSV"]
    click CTCSV href "https://github.com/dkglab/fall-of-rome/tree/main/data/ceramic-types"
    CTQ(["SPARQL CONSTRUCT query"])
    click CTQ "https://github.com/dkglab/fall-of-rome/blob/main/queries/ceramic-types.rq"
    CTRDF["Ceramic types concept scheme (SKOS/RDF)"]
    CTN(["Count concepts using SPARQL"])
    click CTN "https://github.com/dkglab/fall-of-rome/blob/main/queries/count/ceramic-types.rq"
    CTSH(["Validate concepts using SHACL"])
    click CTSH "https://github.com/dkglab/fall-of-rome/blob/main/shapes/ceramic-types.ttl"

    STCSV["Site types CSV"]
    click STCSV href "https://github.com/dkglab/fall-of-rome/tree/main/data/site-types"
    STQ(["SPARQL CONSTRUCT query"])
    click STQ "https://github.com/dkglab/fall-of-rome/blob/main/queries/site-types.rq"
    STRDF["Site types concept scheme (SKOS/RDF)"]
    STN(["Count concepts using SPARQL"])
    click STN "https://github.com/dkglab/fall-of-rome/blob/main/queries/count/site-types.rq"
    STSH(["Validate concepts using SHACL"])
    click STSH "https://github.com/dkglab/fall-of-rome/blob/main/shapes/site-types.ttl"

    CSV["Archaeological sites CSV"]
    click CSV href "https://github.com/dkglab/fall-of-rome/tree/main/data/located-sites"
    Q(["SPARQL CONSTRUCT query"])
    click Q "https://github.com/dkglab/fall-of-rome/blob/main/queries/located-sites.rq"
    RDF["Archaeological sites RDF"]
    N(["Count sites using SPARQL"])
    click N "https://github.com/dkglab/fall-of-rome/blob/main/queries/count/located-sites.rq"
    SH(["Validate sites using SHACL"])
    click SH "https://github.com/dkglab/fall-of-rome/blob/main/shapes/located-sites.ttl"

    MUCSV["Municipalities CSV"]
    click MUCSV href "https://github.com/dkglab/fall-of-rome/tree/main/data/municipalities"
    MUGJ["Municipalities GeoJSON"]
    click MUGJ href "https://github.com/dkglab/fall-of-rome/tree/main/data/municipalities"
    MUQ(["SPARQL CONSTRUCT query"])
    click MUQ "https://github.com/dkglab/fall-of-rome/blob/main/queries/municipalities.rq"
    MURDF["Municipalities gazetteer (PNO/RDF)"]
    MUN(["Count places using SPARQL"])
    click MUN "https://github.com/dkglab/fall-of-rome/blob/main/queries/count/municipalities.rq"
    MUSH(["Validate places using SHACL"])
    click MUSH "https://github.com/dkglab/fall-of-rome/blob/main/shapes/municipalities.ttl"

    RPCSV["Roman provinces CSV"]
    click RPCSV href "https://github.com/dkglab/fall-of-rome/tree/main/data/roman-provinces"
    RPGJ["Roman provinces GeoJSON"]
    click RPGJ href "https://github.com/dkglab/fall-of-rome/tree/main/data/roman-provinces"
    RPQ(["SPARQL CONSTRUCT query"])
    click RPQ "https://github.com/dkglab/fall-of-rome/blob/main/queries/roman-provinces.rq"
    RPRDF["Roman provinces gazetteer (PNO/RDF)"]
    RPN(["Count places using SPARQL"])
    click RPN "https://github.com/dkglab/fall-of-rome/blob/main/queries/count/roman-provinces.rq"
    RPSH(["Validate places using SHACL"])
    click RPSH "https://github.com/dkglab/fall-of-rome/blob/main/shapes/roman-provinces.ttl"

    ARCSV["Analytic regions CSV"]
    click ARCSV href "https://github.com/dkglab/fall-of-rome/tree/main/data/analytic-regions"
    ARGJ["Analytic regions GeoJSON"]
    click ARGJ href "https://github.com/dkglab/fall-of-rome/tree/main/data/analytic-regions"
    ARQ(["SPARQL CONSTRUCT query"])
    click ARQ "https://github.com/dkglab/fall-of-rome/blob/main/queries/analytic-regions.rq"
    ARRDF["Analytic regions gazetteer (Geo/RDF)"]
    ARN(["Count features using SPARQL"])
    click ARN "https://github.com/dkglab/fall-of-rome/blob/main/queries/count/analytic-regions.rq"
    ARSH(["Validate features using SHACL"])
    click ARSH "https://github.com/dkglab/fall-of-rome/blob/main/shapes/analytic-regions.ttl"

 
    CTCSV --> CTQ
    CTQ --> CTRDF
    CTRDF --> CTN
    CTN --> CTSH

    RPCSV --> RPQ
    RPGJ --> RPQ
    RPQ --> RPRDF
    RPRDF --> RPN
    RPN --> RPSH

    ARCSV --> ARQ
    ARGJ --> ARQ
    ARQ --> ARRDF
    ARRDF --> ARN
    ARN --> ARSH

    STCSV --> STQ
    STQ --> STRDF
    STRDF --> STN
    STN --> STSH

    MUCSV --> MUQ
    MUGJ --> MUQ
    MUQ --> MURDF
    MURDF --> MUN
    MUN --> MUSH
    
    STSH --> Q
    MUSH --> Q
    CSV --> Q
    Q --> RDF
    RDF --> N
    N --> SH
    
    IN(["Inference"])

    STSH --> IN
    CTSH --> IN
    RPSH --> IN
    MUSH --> IN
    ARSH --> IN
    SH --> IN

    IN --> DS["RDF dataset"]
    DS --> SN(["SPARQL SELECT using Snowman"])
    TM["HTML templates"] --> SN
    SN --> HTML["Browsable HTML knowledge graph"]
    HTML --> MAP["Dynamic map visualization"]
    DS --> MAP
```