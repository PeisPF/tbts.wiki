# Git Workflow
Questa guida e' descritta in termini di git cli, valida su tutte le piattaforme.
## Sintesi
### Step preliminari
1. Clonare il progetto. Es. `git clone https://github.com/PeisPF/tbts.git`
### Step di sviluppo
1. Assicurarsi di essere sul branch master
2. Quando si inizia una nuova attivita', create un branch `git checkout -b <branch_name>`. Se il branch e' stato creato in precedenza e si e' su master, per cambiare branch, suare `git checkout <branch_name>`
3. Scrivere il codice. 
4. Ogni volta che una parte di codice significativa e' stato scritto, committare. Prima di committare i file devono essere aggiunti alla staging area con `git add <file_name>`. Si possono aggiungere tutti i file modificati con `git add .`. 
5. Committare. Aggiungere sempre un messaggio descrittivo, contenente l'id di Trello. Per esempio: `git commit -m "[TBTS-5] aggiunto il logging"`
6. Come regola, fare la push sul server remoto. `git push origin`. Git dovrebbe chiedere di specificare il nome del branch remoto e suggerira' automaticamente il comando da eseguire. Su Windows, questo step dovrebbe essere automatico.
7. Verificare che il branch sia visibile su Github.
8. Dopo la prima push sul remote, in Github, creare la PR (Pull Request) dal branch. Questo permette di aumentare la visibilita' di quello che stiamo facendo.
9. Durante lo sviluppo sul branch, e' buona norma integrare continuamente cio' che e' stato aggiunto sul master da altri sviluppaturi, con `git merge origin master`
### A sviluppo completato
1. Quando lo sviluppo e' completo, chiedere una review della Pull Request. Per fare cio', su Github, selezionare i reviewer a cui si vuole sottoporre la PR.
2. Una volta ricevuto l'ok, su Github si puo' fare la merge del branch in master.
3. Sempre su Github, cancellare il branch remoto
4. In locale, tornare su master con `git checkout master`
5. Sincronizzarsi con il remote, con `git pull origin`
6. Cancellare il branch locale `git branch -d <branch_name>`

## Best practices
* E' consigliato usare come name del feature branch l'id della card di Trello che stiamo implementando. Per esempio, se l'url della card di Trello e' https://trello.com/c/o9VEnr4t/5-disegnare-texture-per-il-tileset, il branch dovrebbe chiamarsi `TBTS-5_tileset_texture`