# Come iniziare

Quando si inizia la lavorazione di una nuova issue, è necessario creare un branch dal branch di default (attualmente `italia-2.3.13`), rispettando la seguente nomenclatura:

`git checkout -b issue/000-descrizione-issue`

dove `000` è l'id della issue, seguito da una breve descrizione. Ad esempio, con riferimento alla [issue #1](https://github.com/italia/docs.italia.it/issues/1):

`git checkout -b issue/1-translation-update`

Potremmo usare un naming `hotfix/descrizione-hotfix` in caso di ...hotfix.

Se pertinente, contestualmente alla creazione del branch, ricordarsi di aggiornare lo status della issue a "In progress" nella [board di progetto](https://github.com/italia/docs.italia.it/projects/) e assegnarla a sé stessi.

# Come concludere

Una volta completata la lavorazione, sarebbe buona norma verificare che il proprio lavoro non abbia conflitti con il branch di default, che nel frattempo potrebbe aver progredito e contenere nuovi commit. Per fare questo, è necessario effettuare dal proprio branch un `git merge italia-2.3.13` sperando non causi conflitti né di codice né in termini di regressione, e verificare di nuovo sia tutto ok.

A questo punto, è possibile [creare una Pull Request su GitHub](https://help.github.com/en/articles/creating-a-pull-request), in modo che possa essere revisionata da un collega, a cui assegnare la revisione della PR.

Contestualmente al completamento del proprio lavoro, è necessario spostare lo status della issue a "Review in progress" e ri-assegnarla a chi è incaricato di revisionare la PR su GitHub.

Si occuperà lui quindi di verificare il corretto funzionamento della PR e, in caso di problemi, richiedere modifiche. Nel caso in cui finalmente sia tutto ok e la PR sia approvata, si potrà spostare lo status della issue a "Reviewer approved".

A questo punto, è quindi possibile mergiare la PR sul branch di default, deployare sull'ambiente di test e verificarne di nuovo il funzionamento sull'ambiente di test.