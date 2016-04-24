Il caso d'uso principale consiste nell'esecuzione della simulazione.
L'unico altro caso d'uso è implicito e riguarda l'avviamento del sistema.

## UC1: Esecuzione della simulazione
### Formato breve
Un osservatore avvia l'applicazione e osserva, tramite un'opportuna interfaccia grafica, l'evoluzione degli elementi della simulazione.  L'osservatore può anche intervenire tramite i comandi simulati dell'ascensore (chiamata ad uno dei piani oppure richiesta di fermata).  L'osservatore può anche aggiungere delle persone nell'edificio.

### Formato esteso
**Scopo**: progetto Elevator.

**Livello**: obiettivo utente.

**Attore primario**: osservatore.

**Stakeholder**: osservatore.

**Precondizioni**: il sistema è stato avviato.

**Postcondizioni**: l'osservatore ha osservato la simulazione.

**Scenario principale**

La simulazione procede secondo le sue regole. Lo stato del sistema viene visualizzato graficamente.
In particolare vengono visualizzate:
* la posizione dell'ascensore;
* lo stato della sua porta (aperta o chiusa);
* l'elenco dei suoi passeggeri;
* l'elenco delle persone in attesa a ciascun piano dell'edificio.

**Estensioni**

* In qualunque istante l'osservatore può chiamare l'ascensore ad un piano, per prenotare la salita verso un piano superiore o la discesa verso uno inferiore.
* In qualunque istante l'osservatore può richiedere la fermata ad un piano dell'edificio.
* In qualunque istante l'osservatore può aggiungere una nuova persona nell'edificio.

**Requisiti speciali**

La simulazione deve avvenire in tempo reale.

**Varianti tecnologiche**

**Frequenza**
La simulazione è continuamente in esecuzione.

**Open issues**
* Cosa vuole dire "in tempo reale"?
* La velocità della simulazione deve essere impostabile dall'osservatore?
* Qual è un comportamento ragionevole per le persone nell'edificio?
* Bisogna visualizzare altre informazioni (es. stato della prenotazione)?
* Sarebbe opportuno raccogliere delle statistiche (es. numero di viaggi)?
* Bisogna introdurre delle animazioni nella rappresentazione grafica?

## UC1: Esecuzione della simulazione
### Formato breve
Le entità simulate vengono inizializzate e la simulazione viene avviata.