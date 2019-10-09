# Porting di RTD da 2.3.13 a 3.7.x - scelte tecniche

In questo documento elenchiamo le decisioni prese durante il porting di `docs.italia.it` alla versione 3.7.x di Read the Docs.

* [Reimplementazione API REST](https://github.com/italia/docs.italia.it/issues/300):

  Abbiamo eseguito un'analisi sulle attività da compiere per portare le modifiche apportate al codice nella directory `restapi` verso le API v3 di RTD.

  L’analisi ha come oggetto il diff tra il commit `076539117` (release 2.3.13 di RTD) e `HEAD` (al momento posizionata al commit `8b78f269e`) nel branch `italia-2.3.13`.
  Per visualizzare il diff: `git diff 076539117..8b78f269e readthedocs/restapi`

  Di seguito è elencato quanto è stato rilevato:

  - `readthedocs/restapi/client.py`
    
    modifiche prese da upstream

  - `readthedocs/restapi/urls.py`
    
    modifiche prese da upstream

  - `readthedocs/restapi/utils.py`
    
    modifiche a `index_search_request()`, confluiranno nella reimplementazione della funzionalità di search

  - `readthedocs/restapi/views/model_views.py`
    
    modifiche preparatorie ad un eventuale accesso by slug ai progetti (es. `/api/v2 project/<slug>/` al posto di `/api/v2/project/<id>/`); a tale preparazione non è mai stata fatta seguire l’implementazione finale del tipo di accesso, pertanto, anche se non portata alle API v3, non introduce una perdita di funzionalità. Commit di riferimento: `4f3e26dec1ab5abaa0a64b00dcc3b5dc939ffec4`

  - `readthedocs/restapi/views/search_views.py`
    
    modifiche alle view di ricerca, confluiranno nella reimplementazione della funzionalità di search

  - `readthedocs/restapi/views/task_views.py`
    
    modifiche prese da upstream

  Le decisioni prese in merito sono:
  - posticipare il porting delle modifiche alla ricerca in un'attività dedicata di reimplementazione generale
  - non eseguire il porting delle modifiche rimanenti, in quanto già incorporate upstream o di nessun impatto

* [Verifica customizzazione ProjectDetailView](https://github.com/italia/docs.italia.it/issues/304)

  In `ProjectDetailView.get_context_data()`, usiamo `request.is_secure()` (come fatto da upstream) per determinare lo schema (http o https) dell'url del badge. Togliamo pertanto la modifica fatta in precedenza che vincolava invece lo schema al setting `PUBLIC_PROTO`.