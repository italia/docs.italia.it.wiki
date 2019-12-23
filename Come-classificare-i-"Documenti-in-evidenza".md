Per poter modificare la priorità dei documenti (identificati come projects nell'area amministrativa), è necessario agire come Amministratore di Docs Italia (https://docs.italia.it/admin).

È necessario andare nella pagina `/admin/docsitalia/projectorder/` e modificare il campo `priority` per il Documento d'interesse.

![Project order](https://user-images.githubusercontent.com/481084/71350089-c8951600-2570-11ea-8ab0-c223023a727c.png)

Più alto è il valore di `priority`, più in alto sarà il Documento nella lista in Homepage e nei risultati ricerca (a parità di peso nelle chiavi di ricerca ElasticSearch). Il valore di `priority` può essere uguale sui diversi Documenti: in questo caso in Homepage saranno ordinati in base alla data di ultima modifica.