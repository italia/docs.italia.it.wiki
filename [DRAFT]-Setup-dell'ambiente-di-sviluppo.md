Setup dell'ambiente di sviluppo
===============================

* Modificare il file `.env` aggiungendo le seguenti variabili d'ambiente
  valorizzate con le credenziali di produzione:

  - SLUMBER_PASSWORD
  - GITHUB_API_SECRET

  TBD: come condividere i secrets

* Modificare il file `/etc/hosts` aggiungendo:

  ```
  127.0.0.1 local.docs.italia.it
  ::1 local.docs.italia.it
  ```

* Docker avrà necessità di poter allocare memoria sufficiente per far girare tutti i container. Qualora in qualche fase della procedura uno o più container terminasse improvvisamente con status code `137`, è possibile che la quantità di RAM utilizzabile da docker sia troppo limitata, e sia pertanto necessario configurare la propria installazione per consentire un uso maggiore di memoria.

* `docker-compose build`

* `docker-compose up`

* `docker-compose stop` (in un altro terminale se quello corrente dovesse
  essere impegnato dai log di `docker-compose`)

* `bash docker/db_restore.sh /path/to/dump.sql`

* `docker-compose up`

* Verificare che il login su: http://local.docs.italia.it/admin/ (credenziali:
  devadmin/pippo) funzioni correttamente

* Seguire le indicazioni riportate all'URL https://github.com/italia/docs.italia.it/wiki/Configurazione-integrazione-GitHub per eseguire l'integrazione con GitHub. Il dominio di riferimento è `local.docs.italia.it`.

* Dall'admin Django modificare quanto segue:

  - model `Sites`: rinominare `example.com` in `local.docs.italia.it`
  - model `Social applications`, istanza `staging`:
    - impostare client id come rilasciato da GitHub
    - impostare client secret come rilasciato da GitHub
    - lasciare solamente `local.docs.italia.it` nei sites collegati

* Collegarsi a http://local.docs.italia.it/ e verificare che il login tramite GitHub
  funzioni correttamente (se necessario fare logout dall'utente `devadmin`)
  Attenzione: il link di verifica indirizzo email appare in console (non viene eseguito alcun invio reale).

* Configurazione Elasticsearch:

  - `docker-compose exec -T es bin/elasticsearch-plugin install analysis-icu`
  - `docker-compose stop es`
  - `docker-compose start es`
  - `docker-compose exec -T web /virtualenv/bin/python manage.py provision_elasticsearch`
  - `docker-compose exec -T web /virtualenv/bin/python manage.py reindex_elasticsearch`

* Collegarsi a http://local.docs.italia.it/dashboard/ e verificare che l'import dei repository funzioni correttamente:

  - tasto `Import a Project`
  - tasto refresh
  - tasto `+` su `comune-di-tre-civette-sul-como/api-anagrafe-tre-civette-doc`
  - tasto `Build version`

  Verificare che la build termini correttamente.

* Verificare che la funzionalità di ricerca non generi errori: http://local.docs.italia.it/search/?q=documento