The RadarMap contains the representation of the space around the robot.

It is a grid of square elements, each of which is marked with the instant of the last echo detected (obstacle),
the difference between the number of echo signals detected and the number of echo signals not detected
and the instant of last contact detected.

## Camera event

Each camera event must be related to proximity events.
The camera event must be after the proximity event but no later than the correlation time step.

We therefore have that the state of the robot can express the following cases:

- **camera event missing**: camera event missing or preceding proximity event
- **valid camera event**: room event following but not beyond the correlation interval to the proximity event.
- **invalid camera event**: camera event beyond the correlation range so distance information is missing

---
_Release 0.18.0_


