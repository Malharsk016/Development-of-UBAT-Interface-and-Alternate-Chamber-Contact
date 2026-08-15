# UBAT Interface & Alternate Chamber Contact System

Development of a UBAT interface and alternate chamber contact switching system to enable safe, reliable power and signal interfacing during ECU testing operations — with robust switching, validation, and fault isolation logic to improve test reliability, operator safety, and lab efficiency.

## Overview

ECU bench testing that requires switching between a UBAT source and an alternate chamber contact path is prone to switching hazards if handled manually or without timed sequencing — arcing, momentary cross-connection, or an unprotected DUT during transition. This project replaces manual switch-over with an Arduino-driven, relay-based interface that sequences the transition with defined timing, so the UBAT and alternate contact paths are never live simultaneously.

## Architecture

- **Arduino timer-relay controller:** sequences relay switching with defined timing to guarantee break-before-make behavior between the UBAT and alternate chamber contact paths.
- **Relay modules (ElectronicsTree):** provide isolated switching of the power/signal lines, keeping control-side logic electrically separated from the switched high-side path.
- **Proteus simulation (Test.pdsprj / Test1.pdsprj):** schematic capture and circuit simulation used to validate switching/timing behavior before committing to the physical build, catching contact-race and timing issues in simulation rather than on the bench.
- **Controller Control module:** governs the overall switch-over sequencing and control logic for the interface.

```
ECU Test Controller
        |
Arduino Timer-Relay Controller  --(sequenced control signals)-->  Relay Modules
        |                                                              |
   [validated in Proteus                                    UBAT  <-->  Alternate
    simulation pre-build]                                     Chamber Contact
                                                                (mutually exclusive,
                                                                 break-before-make)
```

## Repository Contents

- `Arduino_Timer_Relay.zip` — Arduino firmware for timer-based relay sequencing
- `Controller Control.zip` — control logic for the switch-over sequence
- `ElectronicsTree RelayModules.rar` — relay module driver/reference files
- `Test.pdsprj`, `Test1.pdsprj` — Proteus schematic capture and simulation projects used to validate the design before hardware build

> Note: source is currently packaged as archives without an in-repo build/run guide. Recommended next step: extract firmware and schematics into browsable files with a short setup section (board/relay wiring, required libraries, how to open the Proteus project) so reviewers can inspect the design without downloading and unzipping each archive.

## Skills Demonstrated

Embedded firmware (Arduino, timer-based sequencing), relay-based power/signal switching design, fault isolation logic, circuit simulation and validation in Proteus, hardware test-fixture design for ECU validation workflows.

## Status

Developed as part of ECU test-infrastructure hardware verification and validation work.
