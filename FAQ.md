**Cosa è il metodo Update() e come mai è l'unico entrypoint per la maggior parte degli script?**
Ovviamente la risposta giusta sta qui https://docs.unity3d.com/ScriptReference/MonoBehaviour.html però per comodità la spiego. Update() è un metodo che viene chiamato ad ogni frame, ed è necessario per tutte quelle funzionalità di un oggetto che devono essere verificate continuamente. In questo momento, nel nostro gioco, queste funzionalità si possono dividere in due macrotipi: interazione con l'utente e attività continue. 
Per capire le prime, prendiamo ad esempio il click del mouse dell'utente: questa funzionalità deve essere controllata da tutti gli oggetti che devono interagire con l'utente, e il posto giusto per farlo è proprio la funzione di Update().
Più complesse sono le seconde, prendiamo ad esempio lo spostamento da un tile ad un altro. L'azione non è istantanea, ma avviene in un intervallo di tempo; non è quindi semplicemente definibile una funzione SpostaDaAaB() e invocarla, ma è necessario settare una destinazione per l'oggetto e impostare il suo stato a "in movimento". A quel punto, dentro l'Update(), ci sarà un check che controlla lo stato dell'oggetto e, nel caso in cui questo sia "in movimento", lo sposta verso la sua destinazione, di un pezzettino per ogni frame.

**Come mai dentro il metodo Update() vedo un sacco di vettori moltiplicati per Time.deltaTime()?**
Time.deltaTime() è una funzione statica che permette di recuperare il tempo trascorso dalla renderizzazione dell'ultimo frame da parte del motore di Unity. Il metodo Update() porta con se un problema: non si può contare sul fatto che venga chiamato ad intervalli regolari, in quanto ad un calo o un incremento degli FPS corrisponde un cambiamento della frequenza con cui il metodo viene invocato. Per risolvere a questo problema senza utilizzare il metodo FixedUpdate() (che viene invece chiamato a intervalli regolari, ma dipendenti dalle impostazioni della fisica del gioco), ogni vettore di spostamento viene moltiplicato per Time.deltaTime() ogni volta che sia necessario avere un movimento "fluido" a prescindere dal framerate

**Come faccio ad instanziare un prefab/resource?**

`Object obj = Resources.Load("Cube"); //carico il prefab per nome`

`GameObject go = (GameObject)Instantiate(obj); //lo istanzio ad un GameObject. Questo è equivalente a trascinare il prefab sulla schermata dall'editor`

`go.transform.position = new Vector3(x, y, z) + this.transform.position; //lo piazzo in una posizione x,y,z relativa alla posizione dell'oggetto su cui risiede lo script`