Tutti i comandi vanno lanciati collegandosi alla macchina, attivando il virtualenv e digitando il comando dalla root del repository.

## Rebuild di tutti i progetti

E' possibile fare un build di tutte le versioni dei progetti RTD con un comando shell con il seguente comando:

```
python manage.py rebuild_projects --settings=readthedocs.settings.managed
```
Il comando accetta anche due paremetri:

`--publisher`
`--document`

così da poter limitare il rebuild ad un gruppo di progetti legati ad un determinato publisher o 
lanciare la build di un unico dodumento.

Ad esempio per lanciare le build di tutti i documenti del publisher italia:
```
python manage.py rebuild_projects --publisher=italia --settings=readthedocs.settings.managed 
```

Il comando di rebuild lancia anche la reindicizzazione su Elastic Search dei contenuti dei file generati da sphinx.

## Validazione file metadati

Si può controllare la formattazione dei metadata tramite il seguente comando:

```
python manage.py check_yml --yml <pathdelfile.yml> -- type {document,project,publisher}
```

Se il path del file è una url http il file viene scaricato automaticamente.

# Gestione indici ElasticSearch

Nel caso sia necessario reinizializzare gli indici ElasticSearch per le build già esistenti sono disponibili tre comandi da lanciare in sequenza.

Prima di tutto entrare nella macchina, ottenere i permessi di utente `docs`, attivare `/home/docs/docs.italia.it/virtualenv`, e lanciare i comandi di django-elasticsearch-dsl da `/home/docs/docs.italia.it`:

* ``python manage.py search_index --delete``: elimina completamente l'indice ES
* ``python manage.py search_index --create``: ricrea lo schema dell'indice ES
* ``python manage.py search_index --populate``: rigenera tutti i contenuti di ES. Al contrario di reindex_elasticsearch è sincrono quindi impiega qualche minuto per un rebuild completo.

Per brevità si può usare direttamente:

* ``python manage.py search_index --rebuild``: che esegue in sequenza i tre comandi sopra

### Use di reindex_elasticsearch

`reindex_elasticsearch` assume che model, documento e indice coincidano, cosa non vera per alcune personalizzazioni docsitlia. Per questo motivo `reindex_elasticsearch` emette un'eccezione esplicita quandoviene lanciato

## Ripulire l'indice ES
Nel caso in cui si visualizzino nei risultati di ricerca documenti non associati a publisher project 
è possibile lanciare un comando che ripulisce l'indice:

```
python manage.py clean_es_index --settings=readthedocs.settings.managed
```
Questo comando cancellerà dell'indice quei documenti che non sono associati ad alcun publisher project e rimuoverà dai database quei documenti.