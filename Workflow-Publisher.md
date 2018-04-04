# Workflow Publisher

Tutta questa documentazione fa riferimento al codice presente nel branch `rm-publisher`.

## Requisiti installazione RTD

Per poter avere l'integrazione con Github bisogna prima creare una applicazione Oauth a questo indirizzo: [https://github.com/settings/applications/new](https://github.com/settings/applications/new).

Nella configurazione `Authorization callback URL` bisogna mettere dopo il proprio dominio il path `/accounts/github/login/callback/`.

Una volta creata l'applicazione dall'admin di Django bisogna creare una nuova `Social Applications` dentro l'applicazione `Social Accounts` con i seguenti dati:
- provider `GitHub`
- nome come si preferisce
- Client id, il `Client ID` restituito da Github alla creazione dell'app
- Secret key, il `Client Secret` restituito da Github alla creazione dell'app
- Sites, abilitarlo per il `Site` configurato per l'instanza Django (`settings.SITE_ID`)

## Workflow

Dall'admin di Django creare un nuovo `Publisher` all'interno dell'applicazione `Docsitalia` con i seguenti valori:
- Nome, a scelta
- Slug, il login su github dell'organizzazione, es. per una organizzazione con homepage `https://github.com/mindelladoc` sarà `mindelladoc`
- Publisher Metadata, inserire `{}`, FIXME
- Projects Metadata, inserire `{}`, FIXME
- Docs italia config repo, il nome del repository all'interno della organizzazione che contiene i file di configurazione, default `docs-italia-conf`
- Attivo, flaggato

Ora l'utente può dal suo account importare i repository nel sistema TODO