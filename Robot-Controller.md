Il controller è costituito da 4 processi di controllo.

Il processo di shutdown consiste nella chiusura della comunicazione e dei processi attivi.
Ha priorità su tutti gli altri e una volta completato il controller non può esser più attivato.

Il processo di inizializzazione consiste nell'instaurazione del collegamento con il robot, la configurazione dello stessp.
Durante il processo di inizializzazione gli altri processi vengono interrotti fino al completamento dello stesso.
L'inizializzazione avviene alla partenza del controller e ogni volta che la connessione viene persa.

Il processo di invio comandi interviene ad intervalli prestabiliti controllando se è necessario inviare nuovi comandi per
mantenere sempre il robot allineato ai comandi richiesti (movimento, halt, scanner).
Ogni volta che lo stato richiesto è diverso da quello inviato in precedenza o quando è trascorso un tempo superiore a quello di invio comandi
il processo invia i nuovi comandi al robot.

Il processo di aggiornamento dello stato riceve lo stato del robot aspettando un intervallo minimo e notifica il nuovo stato.

I processi di invio comandi e aggiornamento dello stato sono attivi solo se la connessione con il robot è attiva.

E' necessario disaccoppiare i processi di controllo da quelli inferenziali in quanto possono avere tempi di elaborazione diversi.
I tempi di reazione dei processi di controllo devono essere i più veloci possibili, mentre quelli di elaborazione inferenziale possono essere più lenti.
Per questo si definisce un processo inferenziale che viene attivato ad intervalli non inferiori al tempo di reazione definito che elabora l'ultimo stato disponibile del robot.

Gli eventi generati dal controller sono:

- nuovo stato del robot
- nuovo processo di inferenza
- errore di comunicazione
- start/completamento della procedura di inizializzazione
- eccezioni

in aggiunta per il controller reale si aggiungono gli eventi
- messaggio ricevuto
- messaggio inviato

I comandi a disposizione del motore inferenziale sono quelli di controllo del robot:

- muovi il sensore sonar
- halt
- muovi il robot

## Processo principale

```mermaid
flowchart TD

Start((Start))
Stop(((Stop)))
Shutdown((Shutdown))

InitTrue[init := true\nStart read process]
InitFalse[init := false]
EndTrue[end := true\ninit := false]
EndFalse[end := false]

IsScan{scan?}
IsMove{move?}
IsInit{init?}
IsEnd{End?}

Shutdown --> EndTrue
IsInit -- N --> Close --> IsEnd -- Y --> Stop
IsEnd -- N --> WaitConnect --> Connect

Connect -- Error --> WaitRetry --> IsEnd
Configure -- Error --> Close
Scan -- Error --> InitFalse --> Close
Move -- Error --> InitFalse --> Close

Start --> EndFalse --> Connect --OK --> Configure -- OK --> InitTrue --> IsScan
IsScan -- Y --> Scan --OK --> IsMove
IsScan -- N --> IsMove
IsMove -- Y --> Move -- OK --> Wait
IsMove -- N --> Wait
Wait --> IsInit -- Y --> IsScan 

```

## Processo lettura

```mermaid
flowchart TD

Start((Start))
Stop(((Stop)))

InitFalse[init := false]
SetStatus[hasStatus := true]

IsInit{init?}
IsEnd{End?}

IsInit -- N --> Stop
IsEnd -- Y --> Stop
ReadStatus -- Error --> InitFalse --> Stop

Start --> IsInit -- Y --> ReadStatus -- OK --> SetStatus --> IsEnd -- N --> IsInit

```

## Processo inferenziale

```mermaid
flowchart TD

Start((Start))
Stop(((Stop)))

IsInit{init?}
IsEnd{End?}
HasStatus{Has status?}

IsEnd -- Y --> Stop
Start --> IsEnd -- N --> HasStatus -- Y --> IsInit -- Y --> Process --> Wait --> IsEnd
IsInit -- N --> Wait
HasStatus -- N --> Wait

```

---
_Revision 0.5.2_