La simulazione include due elementi principali: l'ascensore (*Elevator*) e le persone (*Person*) nell'edificio (*Building*).  Si suppone che ci sia un unico ascensore che collega un certo numero di piani.  I piani sono identificati da nomi che non corrispondono necessariamente ad una numerazione progressiva (ad esempio, si potrebbe voler saltare il piano numero 13, oppure chiamare un piano con il nome "T").

## Ascensore
L'ascensore è dotato di una cabina (*Cabin*) si sposta tra i piani (*Floor*). L'accesso all'ascensore avviene tramite le sue porte (*Door*) che possono essere aperte oppure chiuse.  Nella cabina sono posizionati dei tasti per prenotare le fermate ai piani (*DestinationButton*), uno per ciascun piano.  Ai piani, sono invece presenti i tasti per chiamare l'ascensore (*ReservationButton*), uno per prenotare la salita e uno per prenotare la discesa.  La cabina dell'ascensore può ospitare un numero limitato di passeggeri.

### Comportamento dell'ascensore
L'ascensore può essere in attesa, in salita o in discesa.
* Quando è in attesa l'ascensore ha le porte aperte.  Se uno dei tasti di chiamata o di fermata (non al piano corrente) viene premuto, l'ascensore chiude le porte e passa in modalità di salita o di discesa a seconda della richiesta effettuata. 
* Quando l'ascensore è in salita si sposta verso i piani superiori.  Se arriva ad un piano in cui è stata effettuata una chiamata oppure per cui è stata prenotata una fermata, le porte si aprono.  A questo punto, se l'ascensore è richiesto ai piani superiori, le porte si chiudono e la sua corsa prosegue. Altrimenti l'ascensore passa nella modalità di attesa.  Le chiamate per la discesa vengono ignorate se l'ascensore è richiesto ad un piano superiore.  
* Il comportamento nella modalità di discesa è lo stesso di quello nella modalità di salita, ma con le direzioni invertite.

## Persona
Il comportamento della persona nell'edificio viene simulato in modo semplificato.  Ciascuna persona effettua ciclicamente le seguenti azioni:
1. aspetta per un po' di tempo;
2. sceglie un piano a caso, diverso da quello in cui si trova;
3. chiama l'ascensore per la salita o la discesa, a secondo della sua destinazione;
4. sale sull'ascensore;
5. richiede la fermata al piano che ha scelto;
6. quando arriva al piano desiderato scende dall'ascensore;
7. ripete dal punto 1.
