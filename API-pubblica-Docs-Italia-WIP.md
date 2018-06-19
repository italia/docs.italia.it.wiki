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
            "analytics_code": "",
            "canonical_url": "https://docs-italia.teamdigitale.it/docs/anagrafe/it/bozza/",
            "cdn_enabled": false,
            "conf_py_file": "",
            "container_image": null,
            "container_mem_limit": null,
            "container_time_limit": null,
            "default_branch": "",
            "default_version": "bozza",
            "description": "",
            "documentation_type": "sphinx",
            "enable_epub_build": true,
            "enable_pdf_build": true,
            "features": [],
            "id": 32,
            "install_project": false,
            "language": "it",
            "name": "anagrafe",
            "programming_language": "words",
            "python_interpreter": "python",
            "repo": "https://github.com/citta-metropolitana-amba-raba/anagrafe-docs.git",
            "repo_type": "git",
            "requirements_file": "",
            "skip": false,
            "slug": "anagrafe",
            "suffix": ".rst",
            "use_system_packages": false,
            "users": [
                21
            ]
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

* GET ?project={publisher slug}

Filtra i documenti per uno specifico progetto

## Dettaglio documento

* GET /{slug}/

Torna un documento dato il suo slug

```
{
    "analytics_code": "",
    "canonical_url": "https://docs-italia.teamdigitale.it/docs/anagrafe/it/bozza/",
    "cdn_enabled": false,
    "conf_py_file": "",
    "container_image": null,
    "container_mem_limit": null,
    "container_time_limit": null,
    "default_branch": "",
    "default_version": "bozza",
    "description": "",
    "documentation_type": "sphinx",
    "enable_epub_build": true,
    "enable_pdf_build": true,
    "features": [],
    "id": 32,
    "install_project": false,
    "language": "it",
    "name": "anagrafe",
    "programming_language": "words",
    "python_interpreter": "python",
    "repo": "https://github.com/citta-metropolitana-amba-raba/anagrafe-docs.git",
    "repo_type": "git",
    "requirements_file": "",
    "skip": false,
    "slug": "anagrafe",
    "suffix": ".rst",
    "use_system_packages": false,
    "users": [
        21
    ]
}
```