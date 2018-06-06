Quando cambiamo le stringhe su codice / templates / whatever dobbiamo aggiornare le stringhe traducibili, uploadare su transifex, tradurle, scaricare la traduzione italiana aggiornata e commitare il tutto. Ovviamente l'upload dei test può prescindere dalla traduzione ma è importante che in transifex le stringhe da tradurre siano sempre aggiornate.

Aggiorniamo il source file delle traduzioni:

```
cd readthedocs
django-admin makemessages -l en
django-admin compilemessages -l en
```

Upload il po dell'inglese su transifex qua https://www.transifex.com/italia/docsitaliait/djangopo/ dal bottone "Update source file". 

Una volta tradotto l'italiano sempre da https://www.transifex.com/italia/docsitaliait/djangopo/ se si schiaccia sopra alla traduzione italiana scarichiamo il file tramite il link "Download for use".

```
cp for_use_docsitaliait_djangopo_it.po readthedocs/locale/it/LC_MESSAGES/django.po
django-admin compilemessages -l it
```
Committiamo i .po e .mo modificati.