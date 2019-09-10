# Setup dell'ambiente di sviluppo locale

1. Creare il file `.secrets` inserendo le seguenti variabili d'ambiente valorizzate con le credenziali di produzione:

    ```ini
    GITHUB_API_SECRET=
    SLUMBER_PASSWORD=
    ```

2. Modificare il file `/etc/hosts` di sistema aggiungendo:

    ```h
    127.0.0.1   local.docs.italia.it
    ::1         local.docs.italia.it
    ```

3. Effettuare il setup di Docker

    **NOTA**: *Docker avrà necessità di poter allocare memoria sufficiente per far girare tutti i container. Qualora in qualche fase della procedura uno o più container terminasse improvvisamente con status code `137`, è possibile che la quantità di RAM utilizzabile da docker sia troppo limitata, e sia pertanto necessario configurare la propria installazione per consentire un uso maggiore di memoria.*

    ```bash
    docker-compose build
    docker-compose up
    # Eseguire il seguente comando in un altro terminale
    docker-compose stop
    bash docker/db_restore.sh /path/to/dump.sql
    docker-compose up
    ```

4. Verificare il login nella URL http://local.docs.italia.it/admin/ usando *devadmin* come username *pippo* come password.

5. Usando come dominio di riferimento `local.docs.italia.it` seguire i passaggi della guida nella URL https://github.com/italia/docs.italia.it/wiki/Configurazione-integrazione-GitHub per eseguire l'integrazione con GitHub.

6. Dall'admin Django modificare quanto segue:

    1. Nella app `Sites` e model `Sites` e istanza `example.com`:
        1. sostituire `example.com` in `local.docs.italia.it`
        2. cancellare eventuali altre istanze che non siano `local.docs.italia.it`
    2. Nella app `Social Accounts`, model `Social applications` e istanza `staging`:
        1. impostare client id come rilasciato da GitHub al punto 5
        2. impostare client secret come rilasciato da GitHub al punto 5

7. Visitare la URL a http://local.docs.italia.it/ , se necessario fare logout dall'utente `devadmin` e verificare che il login tramite GitHub

    **NOTA**: *il link di verifica indirizzo email appare tra i log in console (non viene eseguito alcun invio reale).*

8. Configurazione Elasticsearch:

    ```bash
    docker-compose exec -T es bin/elasticsearch-plugin install analysis-icu
    docker-compose stop es
    docker-compose start es
    docker-compose exec -T web /virtualenv/bin/python manage.py provision_elasticsearch
    docker-compose exec -T web /virtualenv/bin/python manage.py reindex_elasticsearch
    ```

9. Collegarsi alla URL http://local.docs.italia.it/dashboard/ e verificare che l'import dei repository funzioni correttamente seguendo i seguenti passaggi:

    1. Premere il button `Import a Project`
    2. Premere il button refresh
    3. Premere il button `+` di fianco a `comune-di-tre-civette-sul-como/api-anagrafe-tre-civette-doc`
    4. Premere il button `Build version`
    5. Verificare che la build termini correttamente

10. Verificare che la funzionalità di ricerca funzione visitando ad esempio questa URL http://local.docs.italia.it/search/?q=documento