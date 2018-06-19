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

## Versioni attive di un documento

* GET /{slug}/active_versions/

Torna le versioni attive di un documento

```
{
    "versions": [
        {
            "active": true,
            "built": true,
            "downloads": {
                "epub": "//docs-italia.teamdigitale.it/projects/api-anagrafe-tre-civette-doc/downloads/epub/master/",
                "htmlzip": "//docs-italia.teamdigitale.it/projects/api-anagrafe-tre-civette-doc/downloads/htmlzip/master/",
                "pdf": "//docs-italia.teamdigitale.it/projects/api-anagrafe-tre-civette-doc/downloads/pdf/master/"
            },
            "id": 829,
            "identifier": "origin/master",
            "project": {
                "canonical_url": "https://docs-italia.teamdigitale.it/comune-di-tre-civette-sul-como/anagrafe-di-tre-civette-sul-como/api-anagrafe-tre-civette-doc/en/bozza/",
                "default_branch": "",
                "default_version": "bozza",
                "description": "",
                "documentation_type": "sphinx",
                "id": 28,
                "language": "en",
                "name": "api-anagrafe-tre-civette-doc",
                "programming_language": "words",
                "repo": "https://github.com/comune-di-tre-civette-sul-como/api-anagrafe-tre-civette-doc.git",
                "repo_type": "git",
                "slug": "api-anagrafe-tre-civette-doc",
                "users": [
                    16
                ]
            },
            "slug": "master",
            "type": "branch",
            "verbose_name": "master"
        },
        {
            "active": true,
            "built": true,
            "downloads": {
                "epub": "//docs-italia.teamdigitale.it/projects/api-anagrafe-tre-civette-doc/downloads/epub/bozza/",
                "htmlzip": "//docs-italia.teamdigitale.it/projects/api-anagrafe-tre-civette-doc/downloads/htmlzip/bozza/",
                "pdf": "//docs-italia.teamdigitale.it/projects/api-anagrafe-tre-civette-doc/downloads/pdf/bozza/"
            },
            "id": 828,
            "identifier": "master",
            "project": {
                "canonical_url": "https://docs-italia.teamdigitale.it/comune-di-tre-civette-sul-como/anagrafe-di-tre-civette-sul-como/api-anagrafe-tre-civette-doc/en/bozza/",
                "default_branch": "",
                "default_version": "bozza",
                "description": "",
                "documentation_type": "sphinx",
                "id": 28,
                "language": "en",
                "name": "api-anagrafe-tre-civette-doc",
                "programming_language": "words",
                "repo": "https://github.com/comune-di-tre-civette-sul-como/api-anagrafe-tre-civette-doc.git",
                "repo_type": "git",
                "slug": "api-anagrafe-tre-civette-doc",
                "users": [
                    16
                ]
            },
            "slug": "bozza",
            "type": "branch",
            "verbose_name": "bozza"
        }
    ]
}
```