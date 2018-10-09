# Gestione indici elastic search

Nel caso sia necessario reinizializzare gli indici elastic search per le build già esistenti sono disponibili tre management commands di django da lanciare in sequenza:

* ``clear_elasticsearch``: elimina completamente l'indice ES
* ``provision_elasticsearch``: ricrea lo schema dell'indice ES
* ``reindex_elasticsearch``: rigenera i contenuti dell'indice ES per uno o più progetti (o tutti, senza parametro). Questo comando lancia task celery, che pertanto possono impiegare del tempo ad aggiornare tutto l'indice per tutti i documenti