# Automated Assembly and Quality Check Station

**Industrial automation and quality inspection simulation using Factory I/O and Control I/O.**

> **Project status:** The repository currently contains documentation and screenshots. The native Factory I/O scene and Control I/O logic files are not included, so the simulation cannot be independently opened or verified from this repository yet.

**Project period:** Add the project date and course/semester here.

## Overview

This project documents a simulated assembly and inspection workflow. The described sequence detects a base part and lid, positions them for assembly, presses the lid, checks alignment, and routes the result to an accept or reject path. Production counting and safety interlocks are described in the project materials; their behavior has not been independently verified from the files currently published here.

## Sequence of operation

1. Start the station.
2. Convey a base part to the assembly position.
3. Detect the base part and lid and confirm position.
4. Extend the assembly actuator to press the lid onto the base.
5. Check alignment and route the part to the accept or reject path.
6. Track production counts and return the actuator for the next cycle.

## I/O overview

The README in the original project folder lists these signals. Device/tag mapping is not supplied in the repository, so exact Control I/O tag names and Factory I/O device names still need to be added from the actual project.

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

## Screenshots

Images below are stored under the original project folder while the repository is being reorganized.

### Factory I/O simulation
![Factory I/O simulation](Automated-Assembly-and-Quality-Check-Station/images/factory-io-simulation.png)

### Control I/O logic
![Control I/O logic](Automated-Assembly-and-Quality-Check-Station/images/control-io-logic.png)

The published logic screenshot is too small to reliably read and includes a personal Windows path/taskbar. Replace it with a cropped, legible screenshot before treating it as a logic reference.

### Factory I/O and Control I/O integration
![Integration screenshot](Automated-Assembly-and-Quality-Check-Station/images/factory-io-control-io-integration.png)

### Driver configuration
![Driver configuration](Automated-Assembly-and-Quality-Check-Station/images/driver-configuration.png)

## Verification status

No native project files or test recording are currently available in the repository. The following checks should be run in the simulation and their observed results recorded before claiming successful verification.

| Test | Expected behavior | Result |
|---|---|---|
| Start | Station begins its sequence | Not verified |
| Stop | Normal operation stops | Not verified |
| Emergency stop | Motion/outputs enter the defined safe state | Not verified |
| Reset | Fault state clears when reset conditions are met | Not verified |
| Accept case | Aligned part follows the accept route | Not verified |
| Reject case | Misaligned part follows the reject route | Not verified |
| Counters | Processed/accepted/rejected totals update correctly | Not verified |

## Software and run instructions

The existing project materials identify Factory I/O and Control I/O, but do not state their versions or include runnable project files. Once the native files are uploaded, the intended workflow should be documented with verified versions and steps (open the scene, select the Control I/O driver, open the logic project, then run the simulation).

## Limitations and future work

- The simulation cannot be reproduced from the repository until the Factory I/O scene and Control I/O project are included.
- The published I/O summary does not provide exact tag-to-device mappings.
- The current documentation describes a single station workflow; robustness for repeated cycles, jams, sensor failures, and recovery needs documented tests.
- Future work: publish the native scene and logic, add an HMI, measure cycle time, add timer-based fault detection, and consider implementing the sequence on a physical PLC (for example, CODESYS-compatible hardware).

## Report and project files

- [Project report (PDF)](Automated-Assembly-and-Quality-Check-Station/docs/Project-Report.pdf)
- [Original project README](Automated-Assembly-and-Quality-Check-Station/README.md)
- Native project files: not currently present; add the real Factory I/O scene and Control I/O logic project to make the simulation reproducible.

## Team

The original materials list Hemakanth M, Kishore Kumar, and Roshini. Add each contributor's full name, college/department, and specific contribution after confirming the details with the team.

---

*README updated December 2026. Project period/course details and team contributions should reflect the original project records.*
