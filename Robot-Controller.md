The controller consists of 4 control processes.

The shutdown process consists of closing communication and active processes.
It has priority over all the others and once completed the controller can no longer be activated.

The initialization process consists of establishing the connection with the robot and configuring it.
During the initialization process, other processes are interrupted until the initialization process is completed.
Initialization occurs when the controller starts and whenever the connection is lost.

The command sending process intervenes at pre-established intervals, checking whether new commands need to be sent
always keep the robot aligned with the required commands (move, halt, scan).
Whenever the requested status is different from the one previously sent or when more time than the command sending time has elapsed
the process sends new commands to the robot.

The state update process receives the robot state by waiting a minimum interval and notifies the new state.

The processes of sending commands and updating the status are active only if the connection with the robot is active.I processi di invio comandi e aggiornamento dello stato sono attivi solo se la connessione con il robot è attiva.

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

### Block diagram

```mermaid
flowchart TD

Start((Start))
Stop(((Stop)))
Shutdown((Shutdown))
Reconnect((Reconnect))

SetConnecting[CONNECTING]
SetConnecting1[CONNECTING]
SetConfiguring[CONFIGURING]
SetScan[SCAN]
SetScan1[SCAN]
SetMove[MOVE]
SetWaiting[WAITING]
SetClosing[CLOSING]
SetClosing1[CLOSING]
SetClosing2[CLOSING]
SetClosing3[CLOSING]
SetClosing4[CLOSING]
SetClosing5[CLOSING]
SetWaitingRetry[WAITING_RETRY]
SetWaitingRetry1[WAITING_RETRY]
End1[...]

SetEndTrue[end = true]
SetCloseTrue[close = true]
SetCloseTrue1[close = true]
SetCloseFalse[close = false]
SetOpenTrue[open = true]
SetOpenFalse[open = false]

IsEnd{Is end and \nCONNECTING?}
CheckStatus{Check Status}

Start --> SetConnecting --> CheckStatus

CheckStatus -- CONNECTING --> Connect -- OK --> SetConfiguring --> End1
Connect -- Error --> SetWaitingRetry --> End1

CheckStatus -- CONFIGURING --> Configure -- OK --> SetCloseFalse --> SetOpenTrue --> StartReader --> SetScan --> End1
Configure -- Error --> SetClosing --> End1

CheckStatus -- SCAN\n and not close --> Scan -- OK --> SetMove --> End1
Scan -- Error --> SetClosing1 --> End1

CheckStatus -- MOVE \n and not close --> Move -- OK --> SetWaiting --> End1
Move -- Error --> SetClosing2 --> End1

CheckStatus -- WAITING \nand not close --> Wait --> SetScan1 --> End1

CheckStatus -- SCAN \nand close request --> SetClosing3 --> End1

CheckStatus -- MOVE \nand close request --> SetClosing4 --> End1

CheckStatus -- WAITING \nand close --> SetClosing5 --> End1

CheckStatus -- CLOSING  --> SetOpenFalse --> Close --> SetWaitingRetry1 --> End1

CheckStatus -- WAITING_RETRY --> WaitRetry --> SetConnecting1 --> End1

End1 --> IsEnd

IsEnd -- Y --> Stop
IsEnd -- N --> CheckStatus

Shutdown --> SetEndTrue --> SetCloseTrue

Reconnect --> SetCloseTrue1

```

## Processo lettura

```mermaid
flowchart TD

Start((Start))
Stop(((Stop)))

SetRepeatFalse[exit = true]
EndRepeat[...]

IsExit{not open or exit?}

Start --> IsExit -- N --> ReadStatus -- OK --> SetStatus --> EndRepeat
IsExit -- Y --> Stop
ReadStatus -- Error --> SetRepeatFalse --> EndRepeat
EndRepeat --> IsExit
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
_Revision 0.6.0_