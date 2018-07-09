In questa pagina cerco di scrivere, e tenere aggiornata, la struttura delle directory del progetto, così che non vi perdiate

Assets
* Prefabs: sono oggetti che vengono utilizzati in più punti all'interno della scena, ma che vengono comunque istanziati manualmente nella scena tramite l'editor
* Resources: sono oggetti che vengono utilizzati più volte, e che vengono caricati da script
** Text: file testuali, qui dentro devono finire tutti i file di properties
** UI: resources utilizzate dalla GUI (oggetti bidimensionali)
** Unit: resources relative alle unità (player e NPC)
* Scripts
** Actions: sono le varie azioni possibili e la relativa logica
** Common: conterrà le classi di utilità (ora come ora contiene una classe soltanto che dovrebbe sparire)
** GUI: gli script utilizzati dalla GUI
** Item: script relativi agli oggetti con cui è possibile interagire
** Menu: script del menu principale
** Player: script dell'unità del giocatore, andrà fatta una bella pulizia perchè PlayerController dovrà andare a sparire e gli altri script andranno modificati di conseguenza
** Tests: attualmente contiene tutti gli unittest. Io qui modificherei spostando la cartella Tests ad un livello superiore (stesso livello di Scripts) e replicherei una struttura simile alla cartella Scripts in modo che ad ogni classe corrisponda il relativo UnitTest, nella stessa directory
** Tile: script dell'oggetto tile
** Unit: script comuni tra Player e NPC