In questa pagina cerco di scrivere, e tenere aggiornata, la struttura delle directory del progetto, così che non vi perdiate

Assets
* Prefabs: sono oggetti che vengono utilizzati in più punti all'interno della scena, ma che vengono comunque istanziati manualmente nella scena tramite l'editor
* Resources: sono oggetti che vengono utilizzati più volte, e che vengono caricati da script
1. Text: file testuali, qui dentro devono finire tutti i file di properties
2. UI: resources utilizzate dalla GUI (oggetti bidimensionali)
3. Unit: resources relative alle unità (player e NPC)
* Scripts
1. Actions: sono le varie azioni possibili e la relativa logica
2. Common: conterrà le classi di utilità (ora come ora contiene una classe soltanto che dovrebbe sparire)
3. GUI: gli script utilizzati dalla GUI
4. Item: script relativi agli oggetti con cui è possibile interagire
5. Menu: script del menu principale
6. Player: script dell'unità del giocatore, andrà fatta una bella pulizia perchè PlayerController dovrà andare a sparire e gli altri script andranno modificati di conseguenza
7. Tests: attualmente contiene tutti gli unittest. Io qui modificherei spostando la cartella Tests ad un livello superiore (stesso livello di Scripts) e replicherei una struttura simile alla cartella Scripts in modo che ad ogni classe corrisponda il relativo UnitTest, nella stessa directory
8. Tile: script dell'oggetto tile
9. Unit: script comuni tra Player e NPC