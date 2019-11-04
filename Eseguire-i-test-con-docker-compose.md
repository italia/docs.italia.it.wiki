Per uniformare l'ambiente di test è disponibile un docker-compose ad hoc che fornisce due container per i due test funzionali:

* `py36`: esegue i test standard di readthedocs più quelli di docs italia su python 3.6
* `itresolver`: esegue alcuni test che necessitano del resolver custom di docs italia e vanno lanciati separatamente

## Riga di comando

Per eseguire i test è sufficiente lanciare:

* `docker-compose -f docker-compose-tox.yml build` per aggiornare le immagini
* `docker-compose -f docker-compose-tox.yml run --rm py36` per quelli inclusi nell'envronment `py36` di tox
* `docker-compose -f docker-compose-tox.yml run --rm itresolver` per quelli inclusi nell'envronment `itresolver`
* `docker-compose -f docker-compose-tox.yml up` per eseguire tutti i test in parallelo

### Cleanup

In caso di problemi (ad es dipendenze mancanti) è possibile cancellare il volume usato da tox (`docker volume rm docsitaliait_tox`) e aggiornare le immagini (`docker-compose -f docker-compose-tox.yml build`)

### Opzioni

È possibile fornire opzioni sia a tox che a pytest tramite due variabili d'ambiente da definire prima di eseguire `docker-compose`:

* `TOX_ARGS="..."`: le opzioni fornite in questa variabili sono passate senza modifiche a tox. Ad esempio:

   `TOX_ARGS="-r" docker-compose -f docker-compose-tox.yml run -rm py36`

   forza la creazione ex-novo dell'environment tox.

* `PYTEST_ARGS="..."` le opzioni fornite in questa variabili sono passate senza modifiche a pytest. Ad esempio:

   `PYTEST_ARGS="-x docsitalia" docker-compose -f docker-compose-tox.yml run -rm py36`

    esegue solo i test che matchano la stringa `docsitalia`.