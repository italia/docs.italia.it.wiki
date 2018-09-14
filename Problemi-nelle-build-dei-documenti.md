# Encoding error
`Encoding error:
'ascii' codec can't decode byte 0xc3 in position 38: ordinal not in range(128)`

Se durante la compilazione del documento si incorresse in questo errore probabilmente è
necessario impostare le stringhe come unicode nel file "conf.py":
Ad esempio alla sezione:

`PROJECT Variables`

`settings_project_name = **u"Linee Guida Modello di Interoperabilità"`**

`settings_copyright_copyleft = "Agenzia per l'Italia Digitale"`

`settings_editor_name = "Agenzia per l'Italia Digitale"`

`settings_doc_version = 'Bozza in consultazione'`



Questo va fatto per quelle stringhe che contengono caratteri speciali o lettere accentate.


