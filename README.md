# PLC-SCADA-Based-Automatic-Conveyor-Belt-and-Silo-Filling-System


## 📌 Project Overview

This project demonstrates an industrial automation system using an Allen-Bradley PLC, ProSim simulation, and SCADA. The system automatically controls a conveyor belt and silo filling process using proximity and level sensors.

The PLC controls the conveyor motor and solenoid valve, while the SCADA interface provides real-time monitoring and operator control.

## 🎯 Objectives

- Automate the conveyor belt operation.
- Detect boxes using a proximity sensor.
- Control silo filling using a solenoid valve.
- Monitor the filling level using a level sensor.
- Provide Start/Stop control.
- Monitor the complete process through SCADA.

## 🛠️ Software & Tools Used

- Allen-Bradley PLC
- RSLogix 500
- RSLinx
- ProSim Process Simulator
- SCADA/HMI interface

## ⚙️ System Components

- Conveyor belt
- Conveyor motor
- Silo/tank
- Solenoid valve
- Proximity sensor
- Level sensor
- Start/Stop push buttons
- Run, Fill and Full indicators
- PLC
- SCADA interface

## 🔌 I/O Configuration

### Inputs

| Address | Device | Function |
|---|---|---|
| I:1/1 | Stop Push Button | Stops the system |
| I:1/0 | Start Push Button | Starts the system |
| I:1/3 | Proximity Sensor | Detects the box |
| I:1/4 | Level Sensor | Detects filling level |

### Outputs

| Address | Device | Function |
|---|---|---|
| O:2/0 | Motor | Controls conveyor |
| O:2/1 | Solenoid Valve | Controls filling |
| O:2/2 | Run Indicator | Indicates conveyor running |
| O:2/3 | Fill Indicator | Indicates filling operation |
| O:2/4 | Full Indicator | Indicates full condition |

> Note: The I/O addresses are based on the ladder diagram and simulation screenshots used in this project.

## 🔄 Working Principle

1. The operator presses the *START* button.
2. The PLC starts the conveyor motor.
3. The box moves along the conveyor.
4. The proximity sensor detects the box at the filling position.
5. The conveyor stops.
6. The solenoid valve opens and the silo starts filling the box.
7. The level sensor monitors the filling process.
8. When the required level is reached, the solenoid valve closes.
9. The *FULL* indication is activated.
10. The conveyor restarts and moves the filled box forward.
11. The process can be repeated until the *STOP* button is pressed.

## 🪜 PLC Ladder Logic

The PLC ladder logic is designed to control:

- Start/Stop latching
- Conveyor motor operation
- Proximity-based box detection
- Solenoid valve operation
- Level sensor control
- Run, Fill and Full status indications

### Ladder Logic Diagram

![PLC Ladder Logic](figure_3_plc_ladder_logic_diagram.png)

## 🖥️ SCADA Monitoring

The SCADA interface provides a visual representation of the automated process.

It allows the operator to monitor:

- Conveyor motor status
- Silo filling status
- Proximity sensor status
- Level sensor status
- Start/Stop operation
- Run, Fill and Full indications

### SCADA Screen

![SCADA Monitoring Screen](figure_2_scada_monitoring_screen.png)

## 🏭 PLC Process Simulation

The process was simulated using ProSim to demonstrate the operation of the conveyor, silo, motor, solenoid valve and sensors.

![PLC Conveyor Silo Simulation](figure_1_plc_conveyor_silo_simulation.png)

## 📊 Main Features

- Automatic conveyor control
- Automatic filling operation
- Sensor-based process control
- Solenoid valve control
- Level monitoring
- Start/Stop operation
- SCADA-based monitoring
- PLC ladder logic implementation
- Industrial process simulation

## 💡 Applications

This type of automation system can be applied to:

- Packaging industries
- Material handling systems
- Food processing
- Bottling and filling plants
- Manufacturing industries
- Warehouse automation
- Industrial production lines

## ✅ Project Outcome

The project demonstrates the integration of PLC control, sensors, actuators, process simulation and SCADA monitoring to create a basic industrial automation system.

It provides practical experience in ladder logic programming, sensor-based control, conveyor automation and SCADA visualization.

## 🚀 Future Improvements

The system can be further improved by adding:

- VFD-based conveyor speed control
- Alarm and fault management
- Production counters
- Historical data logging
- SCADA trends
- Automatic fault detection
- Remote monitoring
- HMI recipe management

## 👩‍💻 Author

*Lekshmi H*

### Skills Demonstrated

PLC SCADA Allen-Bradley RSLogix 500 RSLinx ProSim Ladder Logic Industrial Automation Sensors Motor Control Solenoid Valve
