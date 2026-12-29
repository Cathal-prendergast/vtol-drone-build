# Wiring

## Overview

The aircraft uses a centralised electrical system based around the Matek F405-VTOL flight controller.

The battery leads and one ESC are soldered to the flight controller's power board. The other four ESCs are spliced onto the battery leads. The flight controller sends control signals to each ESC and servo.

---

## Power Distribution

The aircraft is powered by a single 4S LiPo battery.

| Where it gets battery power | What |
|---|---|
| Spliced onto the battery leads | Three VTOL ESCs and the pusher ESC |
| Soldered to the flight controller's power board | One VTOL ESC |

The flight controller, receiver, GPS and airspeed sensor are powered through the flight controller's board.

![ESC leads spliced onto the battery lead](../Media/2026-08-17-esc-splices.jpg)

*17 August: the first three ESCs spliced on, before I insulated the joints. The fourth was moved after the first crash.*

---

## Signal Connections

The flight controller sends Pulse Width Modulation signals to:

- Four VTOL ESCs
- One forward propulsion ESC
- Elevator servos
- Left aileron servo
- Right aileron servo

The GPS, receiver and airspeed sensor communicate directly with the flight controller.

---

## Design Considerations

All five ESCs were originally going to be powered from the flight controller's board. The solder joints on its pads kept failing and the rework damaged them, so I changed the design instead of resoldering again. It also keeps most of the motor current off the board.

Keeping the flight controller near the centre of the aircraft also minimises wire lengths and improves weight distribution.

---

## Wiring Diagram

```
4S LiPo battery
      |
      |--- ESC (VTOL) ------ Motor
      |--- ESC (VTOL) ------ Motor
      |--- ESC (VTOL) ------ Motor
      |--- ESC (pusher) ---- Cruise motor
      |
Matek F405-VTOL
      |--- ESC (VTOL) ------ Motor
      |--- GPS and compass
      |--- Receiver
      |--- Airspeed sensor
      |--- 4 servos
      |
      '--- PWM signal to all five ESCs
```
