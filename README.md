# vtol-drone-build
A VTOL quadplane I designed in Onshape, 3D-printed in PLA, wired and configured myself. It has a 1.2 m wingspan, weighs an estimated 3.3 kg and runs ArduPlane on a Matek F405-VTOL.

![Hover attempt 2, 29 October 2026, wings off](https://raw.githubusercontent.com/Cathal-prendergast/vtol-drone-build/main/Media/2026-10-29-hover.gif)

*Hover attempt 2, 29 October 2026, with the wings off.*

| Designed in Onshape | Printed and assembled |
|---|---|
| ![The airframe in Onshape](https://raw.githubusercontent.com/Cathal-prendergast/vtol-drone-build/main/Media/onshape-model.jpg) | ![The assembled aircraft](https://raw.githubusercontent.com/Cathal-prendergast/vtol-drone-build/main/Media/assembled-aircraft.jpg) |

*The carbon fibre tubes and some of the tail aren't shown in the model, and the tail isn't fitted in the photo.*

**Start here:**

- [Build log](Build%20Log/build-log.md): the whole build in order, including the crash and the repair
- [How I got it hovering](Build%20Log/build-log.md#2026-10-29--hover-attempt-2): the faults I found and the gains I changed
- [Wiring](Documents/Wiring.md): why I moved four ESCs off the flight controller
- [Design decisions](Documents/design-decisions.md): why I chose the wing size, material and electronics
- [Wing sizing](Flight%20Theory/lift.md): the lift equation and stall speed
- [Onshape CAD model](https://cad.onshape.com/documents/dc6c3d95712bc08a64883782/w/311f408924852cf70bd93cce/e/4d2703410e0329fb67e0ef8a?renderMode=0&uiState=69da57090b1882f0263f14a8)

**My Project Goals:**

- Design a custom VTOL fixed-wing airframe from scratch in Onshape.
- 3D print and assemble the aircraft.
- Configure and tune ArduPlane for stable flight and VTOL transition.
- Achieve autonomous waypoint flight.

**Current Status:** Phase 4 – First Flight Test

Hovered for about 6 seconds on the second attempt (29 Oct 2026), with the wings off. The build is paused while I sit the Leaving Cert, and I will go back to it in summer 2027. Next is refitting the wings and hovering with them on. Details in the [build log](Build%20Log/build-log.md).

First hover attempt (11 Oct 2026) failed: the aircraft was unstable on take-off, the motors surged and it flipped, breaking part of the airframe. There was no SD card in the flight controller, so no log was recorded. Details in the [build log](Build%20Log/build-log.md).

**Build Phases:**

1. Design: Airframe geometry, motor placement, and layout in Onshape
2. Print & Assemble: 3D printing components and assembling the airframe
3. Initial Configuration: ArduPlane setup
4. First Flight Test: First hover test, basic fixed-wing flight
5. VTOL Transition: Tuning the transition between multirotor and fixed-wing modes
6. Autonomous Flight: Waypoint navigation and automated mission

**Flight Tests:**

- 29 Oct 2026 – Hover attempt 2 (Successful) – [![Hover attempt 2 Video](https://img.youtube.com/vi/KN1wUZc8THk/0.jpg)](https://youtu.be/KN1wUZc8THk), [build log entry](Build%20Log/build-log.md)
- 11 Oct 2026 – Hover attempt 1 (Failed) – [![Hover attempt 1 video](https://img.youtube.com/vi/Yp2SQ7yFBkw/0.jpg)](https://youtu.be/Yp2SQ7yFBkw), [build log entry](Build%20Log/build-log.md)

**Documentation:**

- [Build log](Build%20Log/build-log.md) – dated entries
- [Project overview](Documents/Project-Overview.md)
- [Design decisions](Documents/design-decisions.md)
- [Bill of materials](Documents/Bill-of-Materials.md)
- [Wiring](Documents/Wiring.md)
- [System architecture](Documents/system-architecture.md)
- [3D printing](Manufacturing/3D-printing.md)
- Electronics: [flight controller](Electronics/flight-controller.md) , [power](Electronics/power-system.md) , [propulsion](Electronics/propulsion-system.md) , [GPS](Electronics/gps.md) , [receiver](Electronics/receiver.md) , [airspeed sensor](Electronics/airspeed-sensor.md) , [servos](Electronics/micro-servos.md)
- Flight theory: [lift](Flight%20Theory/lift.md) , [wing loading](Flight%20Theory/Wing-Loading.md) , [thrust-to-weight](Flight%20Theory/thrust-to-weight.md) , [centre of gravity](Flight%20Theory/center-of-gravity.md) , [stability](Flight%20Theory/stability.md) , [VTOL transition](Flight%20Theory/VTOL-Transition.md)
- [Onshape CAD model](https://cad.onshape.com/documents/dc6c3d95712bc08a64883782/w/311f408924852cf70bd93cce/e/4d2703410e0329fb67e0ef8a?renderMode=0&uiState=69da57090b1882f0263f14a8)

**Tech Stack:**

- CAD: Onshape
- Flight Control: ArduPlane, Mission Planner, QGroundControl
