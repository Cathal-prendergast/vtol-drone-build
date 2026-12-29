# Power System

## Overview

The aircraft is powered by a single 4S 5000mAh LiPo battery with an XT90 connector.

The battery provides the main electrical power for the propulsion system and onboard electronics.

---

## Battery

**Battery: Turnigy Rapid 4S 5000mAh 14.8V 100C Lipo**

The battery has a voltage of approximately 14.8V.

It was selected to provide sufficient voltage and capacity for the five-motor propulsion system while keeping the aircraft's overall weight within the design target.

The battery plugs in through an XT90 connector. The battery leads are soldered to the flight controller's battery pads. One ESC is soldered to the board's power pads, and the other four are spliced onto the battery leads.

---

## Power Distribution

```
4S LiPo ---- battery leads ---- Matek F405-VTOL ---- one VTOL ESC
                  |
                  '---- three VTOL ESCs and the pusher ESC
```

The flight controller and other electronics are supplied through the flight controller's power system.

---

## Power Monitoring

Battery monitoring is set to voltage only. Current sensing isn't needed for hover or transition.

---

## Design Considerations

I planned to power all five ESCs from the board, but the solder joints on its pads kept failing. The reasons and the final layout are in [Wiring](../Documents/Wiring.md) and the [build log](../Build%20Log/build-log.md).
