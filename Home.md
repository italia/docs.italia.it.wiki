# Benvenuto sulla Wiki del progetto Docs Italia!

Di seguito sono riportate alcune informazioni di carattere generale sul progetto, tematiche di processo e informazioni tecniche che possono essere utili per contribuire al progetto.

## Documentazione di progetto

* [Post Medium introduttivo](https://medium.com/team-per-la-trasformazione-digitale/docs-italia-open-government-collaborazione-pubblica-amministrazione-progetti-linguaggio-b89ff330e21b)

### Presentazioni interne

* [Progetto](https://docs.google.com/presentation/d/18jujIbEoRVeJQwyv0UQnX8V4tR1CkQ4Y7YsUmWBDFXk/edit#slide=id.g25d7087bb3_0_20) (fine 2017)
* [Sintesi](https://docs.google.com/presentation/d/1boMWmuM3AqHNQ89gCGfeJOWytWlFeHKBWh8ZRe9TfPQ/edit) (Marzo 2018)

### Descrizioni pubbliche del progetto

* [Che cos'è Docs Italia](https://docs.developers.italia.it/che-cos-e-docs-italia/)
* [Guida a Docs Italia](http://guida-docs-italia.readthedocs.io/it/latest/)

## Design

* [Design non definitivo](https://projects.invisionapp.com/share/BSCQ82BKD#/screens
)!
* [Primi layout semi-definitivi della parte di ricerca](https://projects.invisionapp.com/share/P2MHADSNSKR)
* [Riepilogo del funzionamento della ricerca e delle pagine di presentazione di Documenti, Progetti e Amministrazioni](https://docs.google.com/presentation/d/1_oV7oU9cE6t013iUg6PdMbQeQ214hTTd2wJMiCLb4-4/edit?usp=sharing)
* Mock temporaneo per upload convertitore web: https://francescozaia.github.io/docs-upload-page/index.html (repo [qui](https://github.com/francescozaia/docs-upload-page))

## Specifiche tecniche

* [Definizione URL](https://docs.google.com/document/u/1/d/1jvu-MEgAArXrk24pAq4dZgrWUJwgouX1IUhROEywTxQ/edit#)
* [Documentazione Admin Publisher](https://docs.google.com/document/d/1PukXgWO3CC2RRSq1Pig2DrzurDwBjv_i__VdyQmdFFA/edit)
* [Semplificazione Backoffice](https://docs.google.com/document/d/1Wa_8H5vjPprMfsn-p-OQHsMC1QEqAOLf65xoS1dDvRc/edit)

### Lista Tag

https://docs.google.com/spreadsheets/d/1o6PUd4ba8sjhiv2xid98NVkEt5va1JF9lkNwUuHhla4/edit#gid=0

### Repositories

* Docs Italia (piattaforma): https://github.com/italia/docs.italia.it
* Deploy Scripts: https://github.com/italia/docs-italia-deploy-scripts
* Tema: https://github.com/italia/docs-italia-theme (branch `bootstrap-italia`)
* Starter Kit: https://github.com/italia/docs-italia-starter-kit
* Guida a Docs Italia: https://github.com/italia/docs-italia-guide
* Convertitore: https://github.com/italia/docs-italia-convertitore-web
  * Convertitore - comandi: https://github.com/italia/docs-italia-comandi-conversione
  * Convertitore - template: https://github.com/italia/docs-italia-template-conversione
  * Convertitore - filtri Pandoc: https://github.com/italia/docs-italia-pandoc-filters
  * Convertitore - test: https://github.com/italia/docs-italia-test-conversione
  * Convertitore - Pandoc: https://github.com/italia/pandoc
  * Convertitore - Pandoc Types: https://github.com/italia/pandoc-types
  * Convertitore - Pandoc font to style: https://github.com/italia/pandoc-font-to-style


### Ambienti di sviluppo

* ~Dev: http://dev.docs.italia.it/ (`ubuntu@docs.italia.it - 91.206.129.64`)~ (non più utilizzato)
* Staging: https://docs-italia-staging.teamdigitale.it/ (`ubuntu@91.206.129.245`) [branch `italia-dev`]
* Produzione: https://docs.italia.it/ (`docs-admin@51.144.232.45 (RTD), 51.144.238.111 (PSQL), 51.144.237.108 (ES)`) [branch `italia-2.3.13`]

### Inventories

https://drive.google.com/drive/u/1/folders/1E2teK5ngnVOqjoAyAkj6OWFwxfoKHgRB

## Informazioni di processo

* [Creazione di nuove organizzazioni e publisher](Creazione-di-nuove-organizzazioni-e-publisher)

# Getting started

Per iniziare a sviluppare in locale, fare riferimento alla seguente pagina:

* [Setup dell'ambiente di sviluppo locale](Setup-dell'ambiente-di-sviluppo-locale)
* [Eseguire i test con docker-compose](Eseguire-i-test-con-docker-compose)

## Informazioni tecniche

* [API](API)
* [Comandi utili](Comandi-utili)
* [Creazione di nuove organizzazioni e publisher](Creazione-di-nuove-organizzazioni-e-publisher)
* [Configurazione integrazione GitHub](Configurazione-integrazione-GitHub)
* [Come fare in caso di problemi](Come-fare-in-caso-di-problemi)
* [Localizzazione](Localizzazione)
* [Come classificare i "Documenti in evidenza"](Come-classificare-i-"Documenti-in-evidenza")