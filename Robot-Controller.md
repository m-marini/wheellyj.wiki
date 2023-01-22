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

### State diagram

```mermaid
stateDiagram-v2

[*] --> Connecting

Connecting --> Configuring: OK
Configuring --> Scan: OK
Scan --> Move: OK
Move --> Waiting: OK
Waiting --> Scan: Timeout

Configuring --> Closing: Error
Scan --> Closing: Error
Move --> Closing: Error
Waiting --> Closing: Close requested

Closing --> [*]: if end
WaitingRetry --> [*]: if end

Closing --> WaitingRetry: if! not end
Connecting --> WaitingRetry: if error and not end
Connecting --> [*]: if error and end


```

```mermaid
flowchart TD

Start((Start))
Stop(((Stop)))
Shutdown((Shutdown))

InitTrue[init := true\nStart read process]
InitFalse[init := false]
EndTrue[end := true\ninit := false]
EndFalse[end := false]
ConnectedTrue[connected := true]
Connect[waitRetry := false\nConnect]

IsEnd{Is end and \nnot connected?}
CheckStatus{Check Status}

Start --> EndFalse --> SetNotConnected --> IsEnd -- Y --> Stop

IsEnd -- N --> CheckStatus

CheckStatus -- wait retry --> WaitRetry --> SetNotConnected1 --> End1

CheckStatus -- wait --> Wait --> SetSCommand --> End1

CheckStatus -- not connected --> Connected -- OK --> SetNotInit --> End1
Connected -- Error --> SetWaitRetry --> End1

CheckStatus -- not init --> Configure -- OK --> SetScan --> End1
Configure -- Error --> SetClose --> End1

CheckStatus -- close  --> Close --> SetWaitRetry1 --> End1

CheckStatus -- Scan --> Scan -- OK --> SetMove --> End1
Scan -- Error --> SetClose1 --> End1

CheckStatus -- Move --> Move -- OK --> SetWait --> End1
Move -- Error --> SetClose2 --> End1

End1 --> IsEnd

Shutdown --> EndTrue


```

```mermaid
flowchart TD

Start((Start))
Stop(((Stop)))
Shutdown((Shutdown))

InitTrue[init := true\nStart read process]
InitFalse[init := false]
EndTrue[end := true\ninit := false]
EndFalse[end := false]

IsInit{init?}
IsEnd{End?}
IsEnd1{End?}

Shutdown --> EndTrue

Scan -- Error --> InitFalse
Move -- Error --> InitFalse

InitFalse --> Close

Start --> EndFalse --> Connect

Connect --OK --> Configure -- OK --> InitTrue --> Scan

Scan -- OK --> Move -- OK --> Wait --> IsInit -- Y --> Scan

IsInit -- N --> Close

Close --> IsEnd1 -- N --> WaitRetry --> IsEnd -- N --> Connect

Connect -- Error --> WaitRetry

IsEnd -- Y --> Stop
IsEnd1 -- Y --> Stop

Configure -- Error --> Close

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