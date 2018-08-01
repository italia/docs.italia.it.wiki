Tutti i comandi vanno lanciati collegandosi alla macchina, attivando il virtualenv e digitando il comando dalla root del repository.

## Rebuild di tutti i progetti

E' possibile fare un build di tutte le versioni dei progetti RTD con un comando shell con il seguente comando:

```
python manage.py rebuild_projects --settings=readthedocs.settings.managed
```

In questo modo vengono anche reindicizzati su Elastic Search i contenuti dei file.

## Validazione file metadati

Si può controllare la formattazione dei metadata tramite il seguente comando:

```
python manage.py check_yml --yml <pathdelfile.yml> -- type {document,project,publisher}
```

Se il path del file è una url http il file viene scaricato automaticamente.

## Rifare gli indici da zero

Per ricostruire gli indici da zero bisogna eseguire i seguenti comandi:

```
curl  -X DELETE http://localhost:9200/readthedocs
python manage.py provision_elasticsearch --settings=readthedocs.settings.managed
python manage.py reindex_elasticsearch --settings=readthedocs.settings.managed
```