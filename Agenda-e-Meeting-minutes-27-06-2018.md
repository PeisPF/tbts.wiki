# Meeting 27/06/2018

## Agenda

- definire obiettivo per Iterazione 2
- stimare tempistica di conclusione per l'Iterazione 2
- trovare attività che possano essere svolte durante la code review, che coinvolgano sia gli sviluppatori che gli altri

## Partecipanti
- Iacopo
- Matteo
- Michele (connessione ballerina dal treno)
- Teto (solo ascolto)
- Valerio (ultimi 20 minuti)

## Minutes

Durante la prima parte dell'incontro, con Matteo abbiamo definito un po' i termini del prodotto a cui puntiamo a lungo termine. Le idee che a questo punto vorremmo considerare dei punti fissi sono:
- party piccolo. 2/4 unità, con numero preciso da decidere quando avremo definito meglio le classi e il combat system
- ogni "livello" è sostanzialmente l'esplorazione di un dungeon
- i dungeon devono essere generati in maniera casuale
- si vorrebbe puntare anche ad una generazione casuale della questline. Quindi avere un albero dinamico di quest atomiche, che possono verificarsi o meno durante una singola sessione di gioco, e che eventualmente il giocatore potrà scegliere di giocare o meno, e vanno a rendere unica ogni partita. Ogni "quest" potrebbe portare ad una progressione unica del personaggio, rendendo anche la build stessa una cosa unica.
- il combattimento deve essere pesantemente incentrato sul lato tattico più che sul fattore fortuna (tiro per colpire, danni casuali, lento logoramento dei punti ferita). Questo non vuol dire che sicuramente il tiro per colpire non ci sarà, perchè aggiunge una componente tattica di gestione degli imprevisti, ma non deve essere preponderante.

La seconda parte dell'incontro è stata invece dedicata al codice vero e proprio e quindi all'iterazione 2 in senso più stretto. Si è capito che forse l'unico modo per permettere a chi è un po' più indietro sul codice è andare ad analizzarlo riga per riga, e ieri sera ho fatto questo partendo dal PlayerController e analizzando gran parte di PlayerActionScript. E' stato assegnato a Matteo un task minimo (far sì che l'unità si giri in direzione dell'oggetto attivato, quando lo attiva) per permettergli di sfruttare quello che gli è stato spiegato ieri sera, mentre io andrò avanti con il refactoring del codice.