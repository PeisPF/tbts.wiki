# Integrare VS come editor

Cambiare Editor da Unity a VS:
[link](https://code.visualstudio.com/docs/other/unity)

# UnityTests

Tutorial su UnityTest:
[link](https://www.youtube.com/watch?v=TyxDg70hc3g)

### Ulteriori informazioni per aggiungere test

Probabilmente questo va fatto solo una volta ma lo ho scritto qui in caso serva di nuovo.

La parte del playable test non funziona, almeno con il mio Unity devo per forza creare la cartella dei test ma dentro ho solo un tipo di test che posso avere. I test non sanno ricoscere le classi negli script. Ho trovato una soluzione su internet [link](https://forum.unity.com/threads/unit-tests-cannot-find-my-namespaces-classes.515742/) che usa la definizione di Assembly. Ho aggiunto un assembly nella cartella script che ho poi linkato dalla cartella Test. Ulteriore problema e' che VS non riconosce queste dipendenze ma riconosce gli assembly come nuovi progetti, per cui ora tutti gli script sono in un nuovo progetto chiamato script ma bisogna anche aggiungere a mano la referenza nel progetto Test al progetto Script. Cosi facendo sono riuscito ad avere un test banale che compila e passa. 

## Esempi di refactoring per poter testare il codice

Blog con esempi di codice UnitTest:
[link](https://blogs.unity3d.com/2014/07/28/unit-testing-at-the-speed-of-light-with-unity-test-tools)

Altro esempio di separazione tra logica e UI: [link](https://stackoverflow.com/questions/33094653/how-to-instantiate-monobehaviour-objects-in-a-unit-test-on-unity-game-engine-pla)

Altro blog con spiegazione su come poter testare i MonoBehaviour (i.e. player): [link](https://blogs.unity3d.com/2014/06/03/unit-testing-part-2-unit-testing-monobehaviours/).

Da quello che ho capito bisogna implementare dei controller. Io proporrei anche di introdurre degli interactor tra oggetti e player per poter testare piu' facilmente la logica e ridurre le interdipendenze tra player e oggetti.

# Aggiungere una referenza per librerie esterne

Esempio per aggiungere NSubstitute: [link](https://stackoverflow.com/questions/48875798/add-reference-is-missing-in-visual-studio-2017-when-using-with-unity-3d-need-n/48877619)


