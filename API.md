Oltre alle API di readTheDocs, DocsItalia espone una interfaccia REST per fare query sui documenti.

La Root della API è `/docsitalia/api/document/` e sono supportate le seguenti interfacce:

## Lista dei documenti

* `GET /`

Torna paginati i documenti disponibili nella piattaforma

## Lista dei documenti filtrata

* `GET /?tags={comma,separated,tags}`

Filtra le api per uno o più tags

* `GET ?publisher={publisher slug}`

Filtra i documenti per uno specifico publisher

* `GET ?project={project slug}`

Filtra i documenti per uno specifico progetto

## Dettaglio documento

* `GET /{slug}/`

Torna un documento dato il suo slug

## Versioni attive di un documento

* `GET /{slug}/active_versions/`

Torna le versioni attive di un documento