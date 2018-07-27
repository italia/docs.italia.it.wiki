## Rebuild di tutti i progetti

E' possibile fare un build di tutte le versioni dei progetti RTD con un comando shell.

Il comando va lancianto collegandosi alla macchina, attivando il virtual env e scrivendo dalla root del repository:

`python manage.py rebuild_projects --settings=readthedocs.settings.managed`

In questo modo vengono anche reindicizzati su Elastic Search i contenuti dei file.
