# Automated Assembly and Quality Check Station

**Industrial automation and quality inspection simulation using Factory I/O and Control I/O**

**Course:** Industrial Automation Systems (EI23604)  
**Department:** Instrumentation Engineering, MIT Campus, Anna University  
**Project period:** March 2026 (based on the project screenshot dates)

## Overview

This project presents a simulated assembly and quality inspection workflow. A base part and lid are detected and positioned, the assembly actuator presses the lid, an alignment check determines whether the part follows the accept or reject route, and counters track production.

The published materials describe the intended sequence and system I/O. The repository currently provides screenshots and a report; it does not contain the native Factory I/O scene or Control I/O logic project. As a result, the simulation cannot be reproduced from the published files alone.

## Sequence of operation

1. Start the station.
2. Convey a base part to the assembly position.
3. Detect the base part and lid and confirm position.
4. Extend the assembly actuator to press the lid onto the base.
5. Check alignment and route the part to the accept or reject path.
6. Track production counts and return the actuator for the next cycle.

## I/O summary

| Type | Signal | Purpose |
|---|---|---|
| Input | Start pushbutton | Starts the process |
| Input | Stop pushbutton | Stops the process |
| Input | Emergency stop | Requests an emergency stop |
| Input | Reset pushbutton | Resets a fault |
| Input | Base part present sensor | Detects the base part |
| Input | Lid present sensor | Detects the lid |
| Input | Assembly position sensor | Confirms the part position |
| Input | Alignment OK sensor | Reports alignment result |
| Output | Entry conveyor motor | Moves incoming parts |
| Output | Assembly actuator extend/retract | Performs and resets assembly motion |
| Output | Exit conveyor motor | Moves finished parts |
| Output | Running/fault lamps | Indicate operating/fault state |

Exact Control I/O tag names and their mapping to Factory I/O devices are not documented in the files currently published.

## Project screenshots

### Factory I/O simulation
![Factory I/O simulation](Automated-Assembly-and-Quality-Check-Station/images/factory-io-simulation.png)

### Factory I/O and Control I/O integration
![Integration screenshot](Automated-Assembly-and-Quality-Check-Station/images/factory-io-control-io-integration.png)

### Driver configuration
![Driver configuration](Automated-Assembly-and-Quality-Check-Station/images/driver-configuration.png)

The Control I/O logic is summarized as: **start/stop control → part detection and positioning → assembly actuation → alignment inspection → accept/reject routing → production counting**. A readable logic capture and a run video are not included in this publication.

## Software and reproducibility

The project materials identify Factory I/O and Control I/O, but do not give their versions. The native scene and logic project are not present, so the simulation cannot currently be opened and run from this repository. The project report is available at [docs/Project-Report.pdf](Automated-Assembly-and-Quality-Check-Station/docs/Project-Report.pdf).

## Limitations and future work

- The published description uses two part/alignment checks and a fixed sequence; broader fault and recovery behavior is not documented here.
- The exact tag-to-device mapping and native project files are not available in this repository.
- Future work could add a human-machine interface, cycle-time analysis, timer-based fault detection, and implementation on a physical PLC.

## Team

Project team listed in the submitted materials: Hemakanth M., Kishore Kumar, and Roshini. The project is from the Department of Instrumentation Engineering, MIT Campus, Anna University.
