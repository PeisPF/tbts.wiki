Cambiare Editor da Unity a VS:
[link](https://code.visualstudio.com/docs/other/unity)

Tutorial on UnityTest:
[link](https://www.youtube.com/watch?v=TyxDg70hc3g)

La parte del playable test non funziona, almeno la mia versione di Unity e' leggermente diversa; ho creato la cartella Test ma poi posso crere solo un tipo di test, poco male. Il problema e' che la classe di test non ricoscere le classi degli script. Ho trovato una soluzione su internet [link](https://forum.unity.com/threads/unit-tests-cannot-find-my-namespaces-classes.515742/) che usa la definizione di un Assembly. Ho quindi aggiunto un assembly nella cartella script che ho poi linkato in Unity dalla cartella Test. Ulteriore complicazione e' che VS non riconosce queste dipendenze ma riconosce gli assembly come nuovi progetti, per cui ora tutti gli script sono in un nuovo progetto chiamato script ma bisogna aggiungere a mano la referenza al progetto Script nel progetto Test. Aggiungere le dipendenze in VS non viene riconosciuto da Unity per cui servono entrambe le operazioni. Cosi facendo sono riuscito ad avere un test banale che compila e passa. 

Blog con esempi di codice UnitTest:
[link](https://blogs.unity3d.com/2014/07/28/unit-testing-at-the-speed-of-light-with-unity-test-tools)