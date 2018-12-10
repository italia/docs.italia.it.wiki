# Encoding error

`Encoding error: 'ascii' codec can't decode byte 0xc3 in position 38: ordinal not in range(128)`

Se durante la compilazione del documento si incorresse in questo errore probabilmente è necessario impostare le stringhe come unicode nel file "conf.py". Ad esempio alla sezione:

```
settings_project_name = **u**"Linee Guida Modello di Interoperabilit**à**"
settings_copyright_copyleft = "Agenzia per l'Italia Digitale"
settings_editor_name = "Agenzia per l'Italia Digitale"
settings_doc_version = 'Bozza in consultazione'
```

Questo va fatto per quelle stringhe che contengono caratteri speciali o lettere accentate.

# Errore login ngrok

Se non riesci a loggarti quando usi ngrok,  el file di configurazione `readthedocs/settings/managed.py` devi configurare:

```
SESSION_COOKIE_DOMAIN = ''
```

# Errore sulla callback OAuth

Se ricevi un errore sulla callback OAuth diversa da quella configurata ma è uguale, e stai usando http e non https nel tuo setup locale devi settare:

```
ACCOUNT_DEFAULT_HTTP_PROTOCOL = 'http'
```