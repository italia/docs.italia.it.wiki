Per poter avere l'integrazione con Github bisogna prima creare una applicazione OAuth a questo indirizzo: [https://github.com/settings/applications/new](https://github.com/settings/applications/new).

Nella configurazione `Authorization callback URL` bisogna mettere dopo il proprio dominio il path `/accounts/github/login/callback/`.

Dall'admin di Django bisogna creare una nuova `Social Applications` dentro l'applicazione `Social Accounts` con i seguenti dati:
- provider `GitHub`
- nome come si preferisce
- Client id, il `Client ID` restituito da Github alla creazione dell'app
- Secret key, il `Client Secret` restituito da Github alla creazione dell'app
- Sites, abilitarlo per il `Site` configurato per l'instanza Django (`settings.SITE_ID`). Il `Site` dev'essere obbligatoriamente il #1 (per uniformità rispetto a produzione)
- Verificare che:

   - il dominio del site django, quello con cui si accede per il login e quello indicato come callback URL siano identici (anche con lo stesso protocollo)
   - il setting `ACCOUNT_DEFAULT_HTTP_PROTOCOL` corrisponda al protocollo (http o https) effettivamente usato nella propria istanza (default: http)
   - esista 1 e 1 sola applicazione github per il `Site` #1; nel caso si cancelli un'applicazione social, cancellerà anche tutti i token associati, confermare pure la cancellazione.
