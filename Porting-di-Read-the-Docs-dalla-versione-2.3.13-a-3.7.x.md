In questo documento sono elencate le decisioni prese durante il porting di `docs.italia.it` alla versione 3.7.x di Read the Docs.

Issue di riferimento: [#251](https://github.com/italia/docs.italia.it/issues/251)

L'obiettivo è stato avere un aggiornamento con le seguenti caratteristiche:

* nessuna perdita di funzionalità
* limitazione del numero di modifiche effettuate direttamente sul codice upstream
* miglioramento delle possibilità di aggiornamenti futuri

Attività di allineamento:
* [Verifica delle differenze fra la release _2.3.13_ e _3.7.5_ di Read the Docs](#verifica-delle-differenze-fra-la-release-2313-e-375-di-read-the-docs)
* [Verifica delle differenze fra la release _2.3.13_ di Read the Docs e il branch _italia-2.3.13_ di Docs Italia](#verifica-delle-differenze-fra-la-release-2313-di-read-the-docs-e-il-branch-italia-2313-di-docs-italia)
* [Verifica delle personalizzazioni implementate upstream o rese obsolete nella 3.7.5 di Read the Docs](#verifica-delle-personalizzazioni-implementate-upstream-o-rese-obsolete-nella-375-di-read-the-docs)
* [Copia di _readthedocs.docsitalia_ e _readthedocs/templates/docsitalia_](copia-di-readthedocsdocsitalia-e-readthedocstemplatesdocsitalia)
* [Test su Postgres](test-su-postgres)
* [Funzionalità di ricerca](funzionalità-di-ricerca)

## Verifica delle differenze fra la release _2.3.13_ e _3.7.5_ di Read the Docs

È stata fatta un'analisi delle diff  tra il commit `076539117` (release _2.3.13_ di Read the Docs) e il commit `43dd106` (release _3.7.5_ di Read the Docs). Per visualizzare il diff: `git diff 076539117..43dd106`.

L'analisi ha evidenziato:

* Lo spostamento (senza particolari modifiche) di `readthedocs.restapi` a `readthedocs.api.v2`. Questo comporta solo un aggiornamento degli import dove necessario;
* La riscrittura completa delle funzionalità di ricerca.

## Verifica delle differenze fra la release _2.3.13_ di Read the Docs e il branch _italia-2.3.13_ di Docs Italia

È stata fatta un'analisi delle diff  tra il commit `076539117` (release _2.3.13_ di Read the Docs) e `HEAD` (al momento posizionata al commit `8b78f269e`) del branch `italia-2.3.13` di Docs Italia (fork di RTD alla versione _2.3.13_ con le nostre personalizzazioni). Per visualizzare il diff: `git diff 076539117..8b78f269e`

L'analisi ha evidenziato:

* Porting API REST: Le differenze principali riguardano le funzionalità necessarie alla ricerca, che saranno affrontate in fase di reimplementazione della ricerca; le altre modifiche sono invece superate da implementazioni upstream;
* Personalizzazione `ProjectDetailView`: È stata tolta la personalizzazione che usava `PUBLIC_PROTO`, attenendosi all'uso di `request.is_secure()` (come fatto da upstream);
* Personalizzazioni ricerca: Le personalizzazioni della ricerca devono essere completamente reimplementate (si veda issue [#301](https://github.com/italia/docs.italia.it/issues/301)).

## Verifica delle personalizzazioni implementate upstream o rese obsolete nella 3.7.5 di Read the Docs

Diverse piccole personalizzazioni fatte sul branch _italia-2.3.13_ (principalmente in termini di controllo dei permessi) si sono rivelate non necessarie perché reimplementate upstream. Le altre sono state riportate tramite PR specifiche ([#297](https://github.com/italia/docs.italia.it/pull/297), [#298](https://github.com/italia/docs.italia.it/pull/298), [#302](https://github.com/italia/docs.italia.it/pull/302)).

È stato quindi creato un nuovo branch (poi diventato `italia-dev`) direttamente a partire dal branch upstream.

## Copia di _readthedocs.docsitalia_ e _readthedocs/templates/docsitalia_

Sono state Reimplementare personalizzazioni necessarie esterne a `readthedocs.docsitalia`.

Il contenuto di `readthedocs.docsitalia` e `readthedocs/templates/docsitalia` è stato copiato e adattato (principalmente modifica degli import ma anche alcune modifiche secondarie per adattare la API) senza mantenere lo storico git (quindi senza effettuare `merge` o `rebase`) per via dell'elevato volume di conflitti che avrebbe generato.

Le storie sono state mantenute coerenti effettuando un solo merge della storia git con `git merge -s ours origin/italia-2.3.13` dopo aver riportato tutto il codice necessario.

Una parte complessa del porting è stato l'adattamento dei template che è stata gestita come attività ongoing per la difficoltà di fare una valutazione a priori delle personalizzazioni e delle modifiche.

## Test su Postgres

Dal momento che alcune funzionalità di Docs Italia usano feature di PostgreSQL, è stato necessario abilitare postgres su Travis e modificare i test per un loro corretto funzionamento su postgres.

Questo ha comportato principalmente:

- verifica corretta dichiarazione delle fixtures come `fixtures = ['eric', 'test_data']`
- impostare `reset_sequences = True` per avere lo stesso comportamento fra sqlite (db usato originariamente nei test) e postgres

## Funzionalità di ricerca

Le modifiche alla ricerca sono state reimplementate sulle funzioni di ricerca originarie: gli interventi sono stati abbastanza limitati senza perdite di funzionalità. È in programma di rifattorizzare le personalizzazioni in modo da portarle nell'applicazione `readthedocs.docsitalia` per minimizzare conflitti in caso di futuri upgrade.