Quando cambiamo le stringhe su codice / templates / whatever dobbiamo aggiornare le stringhe traducibili, uploadare su transifex, tradurle, scaricare la traduzione italiana aggiornata e fare il commit nel repository del tutto. E` importante che in transifex le stringhe da tradurre siano sempre aggiornate.

Aggiorniamo il source file delle traduzioni:

```
cd readthedocs
django-admin makemessages -l en
django-admin compilemessages -l en
```

Quindi fare l'upload sorgente inglese (`locale/en/LC_MESSAGES/django.po`) su [transifex](https://www.transifex.com/italia/docsitaliait/djangopo/) dal bottone `Update source file`. 

Una volta aggiornata la traduzione italiana si può scaricare il file aggiornato [for_use_docsitaliait_djangopo_it.po](https://www.transifex.com/italia/docsitaliait/djangopo/it/download/for_use/).

Ora bisogna copiare il file scaricato nel posto corretto e compilare la traduzione italiana:
```
cp for_use_docsitaliait_djangopo_it.po locale/it/LC_MESSAGES/django.po
django-admin compilemessages -l it
```
Committiamo i .po e .mo modificati.