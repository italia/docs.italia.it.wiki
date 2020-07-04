## Passi da seguire per il publisher

L’ente (publisher) segue la procedura di inizializzazione descritta [qui](http://guida-docs-italia.readthedocs.io/it/latest/index/come-partecipare.html#procedure-di-autorizzazione-e-di-inizializzazione)

L’ente crea un’organizzazione su GitHub e aggiunge un repository di configurazione (nome del repo **`italia-conf`**) con i dati del publisher **prima** di richiedere l’autorizzazione alla pubblicazione. 

Requisiti delle organizzazioni:

* Per poter importare i repository di una organizzazione un **utente deve rendere pubblica la propria appartenenza all’organizzazione**. Per controllare l’appartenenza bisogna visitare questo indirizzo **https://github.com/orgs/`nome-org`/people** avendo cura di sostituire `nome-org` con il nome della propria organizzazione. L’appartenenza ad una organizzazione è pubblica quando in corrispondenza del proprio nome compare nella tabella la scritta **`Public`** e non `Private`.
* Per permettere ad un utente membro di importare i repository di una organizzazione nei settings di questa su github sotto `Third-party access` **https://github.com/organizations/`nome-org`/settings/oauth_application_policy** bisogna rimuovere ogni restrizione: come `Policy` ci deve essere **`No restrictions`**.
* In alternativa a quest'ultimo passaggio, è possibile dare i permessi esclusivamente all'applicazione "Docs Italia" con i seguenti passaggi:

   * un utente dell'organizzazione github da attivare effettua il login su "Docs Italia" con il proprio account github
   * successivamente lo stesso utente accede alla lista delle proprie appicazioni abilitate **https://github.com/settings/applications#authorized**
   * seleziona l'applicazione "Docs Italia"
   * nella lista dei permessi dell'applicazione sulle proprie organizzazioni seleziona "Grant" o "Request" sull'organizzazione da abilitare a seconda dei propri livelli di permesso sull'organizzazione
   * nel caso si possa richiedere solo il request, un amministratore dell'organizzazione deve approvare la richiesta dalla pagina **https://github.com/organizations/`nome-org`/settings/oauth_application_policy**

Una volta effettuati i passi descritti, l’ente può procedere alle richiesta di approvazione.

#### Completamento procedura e aggiornamento lista documenti

**Successivamente** alla conferma dell'inserimento in docs italia da parte degli amministratori, un utente con appartenenza pubblica all'organizzazione, e permessi sui repository dichiarati nel file `projects_settings.yml`, deve accedere a Docs Italia e aggiornare la lista dei documenti dalla propria dashboard (**https://docs.italia.it/docsitalia/dashboard/import/**) aggiornando la lista stessa dei documenti (usando il pulsante a fianco della dicitura "Filtra repository" :arrows_counterclockwise: )

### Non mi vengono mostrati i repository da importare nella mia dashboard

Per poter importare un documento in Docs Italia la tua partecipazione all'organizzazione del Publisher su GitHub *deve essere pubblica*.

Consulta la documentazione di GitHub per scoprire come fare:
https://help.github.com/articles/publicizing-or-hiding-organization-membership/


***


## Passi da seguire per gli amministratori di Docs Italia

Agli amministratori<sup id="a1">[1](#n1)</sup> di Docs Italia arriva la richiesta di autorizzazione da parte dell’ente, con i riferimenti all’organizzazione. È sufficiente che ci venga fornito l’URL dell’organizzazione GitHub (es.: https://github.com/citta-metropolitana-amba-raba), contenente il repo **`italia-conf`** correttamente popolato (anche per questo si possono valutare automatismi futuri).

Gli amministratori di Docs Italia devono:

* Creare dall’interfaccia di amministrazione https://docs-italia-staging.teamdigitale.it/admin/docsitalia/publisher/add/ un nuovo Publisher, che gestisce l’organizzazione su GitHub che pubblica su Docs Italia. Al momento, possiamo dire che publisher e organizzazione hanno una corrispondenza di 1:1, che possono avere più utenti GitHub al suo interno (si pensi a github.com/italia).

* Il Publisher deve avere un nome, uno slug uguale al **nome dell’organizzazione** nel formato visibile nell’URL di GitHub (es: citta-metropolitana-amba-raba) ed il flag `attivo` segnato<sup id="a2">[2](#n2)</sup> 

### Note

<span id="n1">1.</span> essere amministratore di Docs Italia significa avere un account sulla piattaforma di tipo `staff` con accesso applicazione `docsitalia`. [↩](#a1)

<span id="n2">2.</span> nella homepage verranno mostrati soltanto gli ultimi documenti inseriti il cui **publisher project ha il flag attivo spuntato** [↩](#a2)