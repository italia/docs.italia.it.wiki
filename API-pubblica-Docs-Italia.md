Oltre alle API di readthedocs Docs Italia espone una interfaccia REST per fare query sui documenti.

La Root della api è `/docsitalia/api/document/`. 

Sono supportate le seguenti interfacce:

## Lista dei documenti

* GET /

```
{
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "canonical_url": "https://docs-italia.teamdigitale.it/comune-di-tre-civette-sul-como/anagrafe-di-tre-civette-sul-como/api-anagrafe-tre-civette-doc/en/bozza/",
            "description": "",
            "id": 28,
            "name": "api-anagrafe-tre-civette-doc",
            "publisher": {
                "canonical_url": "https://docs-italia.teamdigitale.it/comune-di-tre-civette-sul-como",
                "name": ""
            },
            "publisher_project": {
                "canonical_url": "https://docs-italia.teamdigitale.it/comune-di-tre-civette-sul-como/anagrafe-di-tre-civette-sul-como",
                "name": ""
            },
            "slug": "api-anagrafe-tre-civette-doc",
            "tags": ['tre-civette']
        }
    ]
}
```

Torna paginati i documenti disponibili nella piattaforma

## Lista dei documenti filtrata

* GET /?tags={comma,separated,tags}

Filtra le api per uno o più tags

* GET ?publisher={publisher slug}

Filtra i documenti per uno specifico publisher

* GET ?project={project slug}

Filtra i documenti per uno specifico progetto

## Dettaglio documento

* GET /{slug}/

Torna un documento dato il suo slug

```
{
    "canonical_url": "https://docs-italia.teamdigitale.it/comune-di-tre-civette-sul-como/anagrafe-di-tre-civette-sul-como/api-anagrafe-tre-civette-doc/en/bozza/",
    "description": "",
    "id": 28,
    "name": "api-anagrafe-tre-civette-doc",
    "publisher": {
        "canonical_url": "https://docs-italia.teamdigitale.it/comune-di-tre-civette-sul-como",
        "name": ""
    },
    "publisher_project": {
        "canonical_url": "https://docs-italia.teamdigitale.it/comune-di-tre-civette-sul-como/anagrafe-di-tre-civette-sul-como",
        "name": ""
    },
    "slug": "api-anagrafe-tre-civette-doc",
    "tags": ['tre-civette']
}
```