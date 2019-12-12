# Porting di RTD da 2.3.13 a 3.7.x - scelte tecniche

In questo documento elenchiamo le decisioni prese durante il porting di `docs.italia.it` alla versione 3.7.x di Read the Docs.

La issue di riferimento è #251

In generale è stato deciso di:

* Verificare le differenze fra la release 2.3.13 e 3.7.5 di RTD [D1]
* Verificare le differenze fra la release 2.3.13 di TD e italia-2.3.13 [D2]
* Verificare quali personalizzazioni in D1 sono state implementate upstream / rese obsolete nella 3.7.5
* Creare un nuovo branch (poi diventanto `italia-dev`) direttamente a partire dal branch upstream
* Reimplementare personalizzazioni necessarie esterne a `readthedocs.docsitalia` 
* Copiare `readthedocs.docsitalia` (e `readthedocs/templates/docsitalia`) senza mantenere lo storico git 
* Funzionamento test su Postgres
* Funzionalità di ricerca

L'obiettivo era avere un aggiornamento con le seguenti caratteristiche:

- nessuna perdita di funzionalità
- limitazione del numero di modifiche effettuate direttamente sul codice upstream
- miglioramento delle possibilità di aggiornamenti futuri

## Verifica differenze 2.3.13 RTD / 3.7.5 RTD

È stata fatta un'analisi delle diff  tra il commit `076539117` (release 2.3.13 di RTD) e il commit `43dd106`corrispondente al tag 3.7.5.
Per visualizzare il diff: `git diff 076539117..43dd106`

L'analisi ha evidenziato:

* Lo spostamento (senza particolari modifiche) di `readthedocs.restapi` a `readthedocs.api.v2`. Questo comporta solo un aggiornamento degli import dove necessario

* La riscrittura completa delle funzionalità di ricerca

## Verifica differenze 2.3.13 RTD / italia-2.3.13

È stata fatta un'analisi delle diff  tra il commit `076539117` (release 2.3.13 di RTD) e `HEAD` (al momento posizionata al commit `8b78f269e`) nel branch `italia-2.3.13`.
Per visualizzare il diff: `git diff 076539117..8b78f269e`

Principali risultati:

* Porting API REST: Le differenze principali riguardano le funzionalità necessarie alla ricerca, che saranno affrontate in fase di reimplementazione della ricerca; le altre modifiche sono invece superate da implementazioni upstream

* Personalizzazione ProjectDetailView: È stata tolta la personalizzazione che usava `PUBLIC_PROTO`, attenendosi all'uso di `request.is_secure()` (come fatto da upstream)

* Personalizzazioni ricerca: Le personalizzazioni della ricerca devono essere completamente reimplementate (si veda issue #301)

## Verificare personalizzazioni italia-2.3.13

Diverse piccole personalizzazioni (principalmente in termini di controllo dei permessi) si sono rivelate non necessarie perché reimplementate upstream.

Le altre sono state riportate tramite PR specifiche (inizialmente #297, #298, #302)

## Copia di `readthedocs.docsitalia`

Il contenuto di `readthedocs.docsitalia` e `readthedocs/templates/docsitalia` è stato copiato e adattato (principalmente modifica degli import ma anche alcune modifiche secondarie per adattare la API) senza mantenere lo storico git (quindi senza effettuare `merge` o `rebase`) per via dell'elevato volume di conflitti che avrebbe generato.
Le storie sono state manutenute coerenti effettuando un solo merge della storia git con `git merge -s ours origin/italia-2.3.13` dopo aver riportato tutto il codice necessario.

Una parte complessa del porting è stato l'adattamento dei template che è stata gestita come attività ongoing per la difficoltà di fare una valutazione a priori delle personalizzazioni e delle modifiche.

## Funzionamento test su PostgreSQL

Dal momento che alcune funzionalità di docsitalia usano feature di PostgreSQL è stato necessario abilitare postgres su travis e modificare i test per un loro corretto funzionamento su postgres.

Questo ha comportato principalmente:

- verifica corretta dichiarazione delle fixtures come `fixtures = ['eric', 'test_data']`
- impostare `reset_sequences = True` per avere lo stesso comportamento fra sqlite (db usato originariamente nei test) e postgres

## Funzionalità di ricerca

Le modifiche alla ricerca sono state reimplementate sulle funzioni di ricerca originarie: gli interventi sono stati abbastanza limitati senza perdite di funzionalità. È in programma di rifattorizzare le personalizzazioni in modo da portarle nell'applicazione `readthedocs.docsitalia` per minimizzare conflitti in caso di futuri upgrade.