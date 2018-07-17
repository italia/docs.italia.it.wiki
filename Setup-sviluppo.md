## Non riesco a loggarmi quando uso ngrok

Nel file di configurazione `readthedocs/serttings/managed.py` devi configurare:

```
    SESSION_COOKIE_DOMAIN = ''
```

## Ricevo un errore sulla callback OAuth diversa da quella configurata ma è uguale

Se stai usando http e non https nel tuo setup locale devi settare:

```
    ACCOUNT_DEFAULT_HTTP_PROTOCOL = 'http'
```