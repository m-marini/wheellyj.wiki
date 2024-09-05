The RadarMap contains the representation of the space around the robot.

It is a grid of square elements, each of which is marked with the instant of the last echo detected (obstacle),
the difference between the number of echo signals detected and the number of echo signals not detected
and the instant of last contact detected.

quando si presenta un rilievo di eco per ogni elemento della griglia vengono calcolati il punto più vicino e più lontano dalla posizione del sensore nel campo ricettivo del sensore stesso (direzine e distanza) poi l'elemento viene aggiornato come segue:

se esiste il punto più vicino ed è prima della distanza massima ed il segnale è un eco
allora viene aggiunto un segnale di eco all'elemento della mappa

se esiste il punto più vicino ed è prima della distanza massima ed il segnale non è un eco e il segnale è dopo il punto più vicino
allora viene aggiunto un segnale di eco all'elemento della mappa

altrimenti non viene aggornato nulla

## Camera event

Each camera event must be related to proximity events.
The camera event must be after the proximity event but no later than the correlation time step.

We therefore have that the state of the robot can express the following cases:

- **camera event missing**: camera event missing or preceding proximity event
- **valid camera event**: room event following but not beyond the correlation interval to the proximity event.
- **invalid camera event**: camera event beyond the correlation range so distance information is missing

---
_Release 0.18.0_


