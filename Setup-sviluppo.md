## Non riesco a loggarmi quando uso ngrok

Nel file di configurazione `readthedocs/serttings/managed.py` devi configurare:

```
    SESSION_COOKIE_DOMAIN = ''
```