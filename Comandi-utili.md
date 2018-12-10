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

Prima di tutto entrare nella macchina, ottenere i permessi di `root`, attivare `/home/docs/docs.italia.it/virtualenv`, e lanciare i seguenti comandi da `/home/docs/docs.italia.it`:

* ``python manage.py clear_elasticsearch``: elimina completamente l'indice ES
* ``python manage.py provision_elasticsearch``: ricrea lo schema dell'indice ES
* ``python manage.py reindex_elasticsearch``: rigenera i contenuti dell'indice ES per uno o più progetti (o tutti, senza parametro). Questo comando lancia task celery, che pertanto possono impiegare del tempo ad aggiornare tutto l'indice per tutti i documenti


Per ricostruire gli indici da zero bisogna eseguire i seguenti comandi:

```
python manage.py clear_elasticsearch --settings=readthedocs.settings.managed
python manage.py provision_elasticsearch --settings=readthedocs.settings.managed
python manage.py reindex_elasticsearch --settings=readthedocs.settings.managed
```

## Ripulire l'indice ES
Nel caso in cui si visualizzino nei risultati di ricerca documenti non associati a publisher project 
è possibile lanciare un comando che ripulisce l'indice:

```
python manage.py clean_es_index --settings=readthedocs.settings.managed
```
Questo comando cancellerà dell'indice quei documenti che non sono associati ad alcun publisher project e rimuoverà dai database quei documenti.