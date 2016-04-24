Il progetto segue un'architettura a strati (dominio e interfaccia utente).

## Strato del dominio
![Strato di dominio (UML)](https://raw.githubusercontent.com/claudio-unipv/Elevator/master/uml/elevator-project.png)

### Scelte progettuali
* La classe `Building` viene scelta come Facade Controller in quanto secondo il modello di dominio ha accesso a tutti gli elementi della simulazione. `Elevator` sarebbe stata una possibile alternativa.
* Si è osservato che la distinzione tra ascensore, cabina e porte non fosse utile.
* Si è osservato che le informazioni relative ai pulsanti fossero minime (premuto oppure no) e che potessere essere memorizzate direttamente nella classe `Floor` (visto che i pulsanti si riferiscono ai piani).
* I piani sono collegati tra loro in una lista concatenata.
* Il comportamento dell'ascensore è modellato tramite il **pattern State**.
* Il pattern Observer consentirà all'interfaccia di visualizzare prontamente la dinamica del sistema.
* Persone e ascensore hanno comportamenti asincroni e indipendenti, pertanto le loro classi sono attive (thread).

## Strato dell'interfaccia utente
![Strato di dominio (UML)](https://raw.githubusercontent.com/claudio-unipv/Elevator/master/uml/elevator-ui.png)

### Scelte progettuali
* La separazione modello-vista viene ottenuta, e le classi dell'interfaccia utente hanno visibilità unicamente delle classi `Building` e `ElevatorObserver` (una separazione meno stretta non sarebbe necessariamente stata negativa).
* La classe `Simulation` avvia una versione puramente testuale della simulazione.
