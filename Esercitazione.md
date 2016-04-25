L'esercitazione richiede la modifica del codice del progetto.
Poiché è stato iscritto alcun collaboratore, occorre creare una propria copia
del repository.
Per fare ciò si consiglia di effettuare un "fork" del progetto premendo l'apposito tasto
in alto a destra della pagina github.

Dopo aver effettuato il fork si può eseguire il "clone" tramite il comando in netbeans
(o dalla riga di comando).  Attenzione a prelevare il link al nuovo repository dal proprio account e
non dalla sua posizione originaria. 

## Esercizio 1

Completare il progetto in modo che si possa eseguire la simulazione in modalità testuale.
Per fare ciò bisogna modificare i corpi dei metodi:

* `elevator.run`
* `elevator.exit`
* `elevator.openDoors`
* `person.movePerson`

Per completare i metodi si consiglia di fare riferimento al [[Modello di progetto]] e di trarre
spunto dai metodi già implementati.

## Esercizio 2

Aggiungere al progetto un'interfaccia grafica che

* mostri lo stato della simulazione in tempo reale;
* consenta di aggiungere una nuova persona alla simulazione;
* consenta di chiamare l'ascensore ad un piano per la salita o la discesa;
* consenta di richiedere la fermata ad un piano specifico.

Il [[Modello di progetto]] suggerisce la modalità di integrazione nel progetto dell'interfaccia utente.