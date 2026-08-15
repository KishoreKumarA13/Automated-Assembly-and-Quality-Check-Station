# Automated Assembly and Quality Check Station

> Simulation of an automated assembly and quality inspection process using **Factory I/O** and **Control I/O**.

## 📌 Overview

This project simulates an automated assembly and quality inspection station. Base parts and lids are detected using sensors, assembled using an actuator, inspected for alignment, and then routed through either the accepted or rejected path.

The system demonstrates **sequential control, interlocking, sensor-based inspection, actuator control, safety handling, fault reset, and production monitoring**.

## 🎯 Objectives

- Design an automated assembly and inspection system
- Simulate the industrial process using Factory I/O
- Implement the control logic using Control I/O
- Perform quality inspection using sensors
- Handle accepted and rejected parts
- Monitor production using counters

## ⚙️ Sequence of Operation

1. The operator starts the system using the **Start pushbutton**.
2. The **entry conveyor** moves the base part toward the assembly station.
3. Sensors detect the presence of the **base part** and **lid**.
4. The system verifies that the part has reached the correct **assembly position**.
5. The assembly actuator extends to press the lid onto the base part.
6. The assembled part undergoes **alignment inspection**.
7. If alignment is satisfactory, the part follows the **accept path**.
8. If alignment is not satisfactory, the part follows the **reject path**.
9. Production counters track the processed, accepted, and rejected parts.
10. The cycle repeats for the next part.

## 🔌 Input / Output Overview

### Digital Inputs

| Input | Function |
|---|---|
| Start Pushbutton | Starts the system |
| Stop Pushbutton | Stops the system |
| Emergency Stop | Immediately stops the process |
| Reset Pushbutton | Clears faults |
| Base Part Present Sensor | Detects the base part |
| Lid Present Sensor | Detects the lid |
| Assembly Position Sensor | Confirms assembly position |
| Alignment OK Sensor | Checks alignment |

### Digital Outputs

| Output | Function |
|---|---|
| Entry Conveyor Motor | Moves incoming base parts |
| Assembly Actuator Extend | Presses the lid onto the base |
| Assembly Actuator Retract | Retracts the actuator |
| Exit Conveyor Motor | Moves finished parts |
| Running Lamp | Indicates system operation |
| Fault Lamp | Indicates a fault condition |

## 🛠️ Software Used

- **Factory I/O** — 3D industrial process simulation
- **Control I/O** — Control logic implementation and real-time interaction with the simulation

## 🖼️ Project Implementation

### Factory I/O Simulation

![Factory I/O Simulation](images/factory-io-simulation.png)

### Control I/O Logic

![Control I/O Logic](images/control-io-logic.png)

### Factory I/O and Control I/O Integration

![Integration](images/factory-io-control-io-integration.png)

### Driver Configuration

![Driver Configuration](images/driver-configuration.png)

## 📁 Repository Structure

```text
Automated-Assembly-and-Quality-Check-Station/
├── README.md
├── docs/
│   └── Project-Report.pdf
├── images/
│   ├── factory-io-simulation.png
│   ├── control-io-logic.png
│   ├── factory-io-new-scene.png
│   ├── factory-io-control-io-integration.png
│   └── driver-configuration.png
└── project-files/
    ├── Factory-IO/
    └── Control-IO/
```

> If available, the original Factory I/O scene and Control I/O project files can be added to their respective folders.

## 🔑 Key Concepts Demonstrated

- Industrial Automation
- Factory Simulation
- Sequential Control
- Sensor-Based Quality Inspection
- Interlocking
- Actuator Control
- Accept / Reject Handling
- Emergency Stop and Reset Logic
- Fault Handling
- Production Counting
- Real-Time Control

## 📄 Documentation

The complete project report is available in the [`docs`](docs/) folder.

## 👥 Team

- Hemakanth M
- Kishore Kumar
- Roshini

## 📌 Conclusion

The project successfully demonstrates an automated assembly and quality inspection workflow using Factory I/O and Control I/O. The simulation performs assembly, inspection, and sorting operations while incorporating safety features, fault handling, sequencing, and interlocking.
