# Detailed Design - Cleaning Subsystem

**James Tyler and Nate Wiser**

## General Requirements for the Document

This document describes the detailed design of the cleaning subsystem. Upon reviewing this design, the reader should have a clear understanding of:

- How the subsystem integrates within the overall solution.
- The specifications and constraints relevant to the subsystem.
- The reasoning behind important design decisions.
- The procedure for constructing the solution.

The document includes:

- Function of the subsystem.
- Specifications and constraints.
- Overview of the proposed solution.
- Interfaces with other subsystems.
- 3D models of custom mechanical components, if applicable.
- Buildable schematic.
- Printed circuit board layout, if applicable.
- Operational flowcharts.
- Bill of materials.
- Analysis of design decisions.
- References.

## Function of the Subsystem - James

The cleaning subsystem is responsible for monitoring and coordinating the cleaning operations performed on manufactured parts at Flexial Corporation. Its purpose is to ensure that each part completes the required cleaning steps under the specified operating conditions while maintaining accurate records of process measurements, elapsed time, and completion status. These functions support consistent cleaning operations and provide the information necessary to determine whether a part has satisfied the established process requirements.

The subsystem consists of four cleaning stations, identified as C1 through C4, associated Duraloom equipment, and a drying oven. The individual stations perform chemical washing, air-blow processing, water rinsing, and conductivity-controlled rinsing. Depending on the station, the system monitors pH, temperature, chemical concentration, conductivity, airflow, and processing time.

The cleaning subsystem operates through Flexial's selected Allen-Bradley ControlLogix 5580 programmable logic controller (PLC) and Compact 5000 remote input/output (I/O) architecture. The controller collects equipment information, executes cleaning routines, monitors operating conditions, and provides the necessary operator notifications.

Each part or work order is identified through barcode scanning as it enters and exits the required stations. The system associates the identification information with the recorded process conditions and determines whether each cleaning step was completed successfully. A part that does not meet the required operating conditions or processing time is flagged as incomplete for operator review.

Upon completion, the cleaning subsystem provides the relevant manufacturing records to the approved tracking and data-management interface. This allows Flexial to retain a documented history of cleaning operations and determine whether parts are eligible to proceed to subsequent manufacturing processes.

## Specifications and Constraints

The cleaning subsystem consists of four tanks: an acid tank, a drying tank, a tap water tank, and a distilled water tank. The system will use an Allen-Bradley ControlLogix 5580 PLC and Compact 5000 remote I/O modules to monitor sensor readings and process timing.

Each tank will have a green START light and a red STOP light mounted on the wall directly above it. These lights will indicate the status of the process timer. FactoryTalk Optix will allow operators to monitor sensor readings, process timers, warnings, alarms, and historical data.

### Specifications

- **Acid Tank**
  - **Design Requirement:** The acid tank shall be monitored using the applicable pH, temperature, and chemical concentration sensors. Operating limits shall be confirmed by Flexial.
  - **Verification:** Simulate sensor readings inside and outside the approved operating limits and verify the PLC response.

- **Drying Tank**
  - **Design Requirement:** The drying tank shall monitor temperature and drying time. Temperature and timing limits shall be confirmed by Flexial.
  - **Verification:** Compare temperature readings to a calibrated reference and verify the operation of the process timer.

- **Tap Water Tank**
  - **Design Requirement:** The tap water tank shall monitor pH. The proposed acceptable pH range is 7 ± 0.1, pending confirmation.
  - **Verification:** Simulate pH readings inside and outside the approved range and verify the PLC response.

- **Distilled Water Tank**
  - **Design Requirement:** The distilled water tank shall monitor pH and conductivity/TDS. Operating limits shall be confirmed by Flexial.
  - **Verification:** Compare sensor readings to known reference solutions and verify that the PLC displays the correct measurements.

- **pH Sensor Accuracy**
  - **Design Requirement:** All pH sensors shall have an accuracy of ±0.1 pH or better.
  - **Verification:** Compare sensor readings to calibrated pH reference solutions and verify that the error does not exceed 0.1 pH.

- **Temperature Sensor Accuracy**
  - **Design Requirement:** Temperature sensors shall have an accuracy of ±2°F or better, with ±1°F preferred.
  - **Verification:** Compare sensor readings to a calibrated temperature reference and verify that the error does not exceed 2°F.

- **Temperature Sensor Selection**
  - **Design Requirement:** Temperature measurements shall use thermocouples with suitable protective tubes or RTDs with compatible 4–20 mA transmitters.
  - **Verification:** Review manufacturer specifications and compare sensor readings to a calibrated temperature reference.

- **Analog Inputs**
  - **Design Requirement:** Analog sensor transmitters shall provide 4–20 mA signals compatible with Compact 5000 analog input modules.
  - **Verification:** Apply 4 mA, 12 mA, and 20 mA signals using a loop calibrator and verify the corresponding PLC readings.

- **PLC and Remote I/O**
  - **Design Requirement:** The system shall use an Allen-Bradley ControlLogix 5580 PLC and Compact 5000 remote I/O modules.
  - **Verification:** Confirm communication between the PLC and remote I/O modules and test all assigned inputs and outputs.

- **Process Timing**
  - **Design Requirement:** Each tank shall have an independent process timer using a PLC Add-On Instruction (AOI). The AOI shall accept set time, start, reset, warning time, and alarm time inputs.
  - **Verification:** Enter known time settings and verify that each timer operates independently.

- **Process Timer Outputs**
  - **Design Requirement:** Each timing AOI shall provide total run time, remaining time, OK status, warning status, and alarm status. Time values shall be displayed in hours, minutes, and seconds.
  - **Verification:** Run each timer through its configured time limits and verify that the correct outputs are activated.

- **START/STOP Indicator Lights**
  - **Design Requirement:** Each of the four tanks shall have one green START light and one red STOP light mounted on the wall directly above it. The lights shall indicate the status of the corresponding process timer.
  - **Verification:** Operate each process timer and verify that the correct indicator light turns on.

- **Digital Outputs**
  - **Design Requirement:** Eight independent digital outputs shall control the four green START lights and four red STOP lights.
  - **Verification:** Test all eight digital outputs and confirm that each controls the correct indicator light.

- **Warning Status**
  - **Design Requirement:** The PLC shall generate a warning when a sensor reading approaches its acceptable operating limit but remains within the allowed range.
  - **Verification:** Simulate sensor readings within the configured warning range and verify that a warning appears in FactoryTalk Optix.

- **Alarm Status**
  - **Design Requirement:** The PLC shall generate an alarm when a sensor reading falls outside its acceptable operating range.
  - **Verification:** Simulate readings above and below the approved operating limits and verify that an alarm appears in FactoryTalk Optix.

- **Power Supply**
  - **Design Requirement:** Indicator lights and compatible field devices shall operate using 24 VDC.
  - **Verification:** Measure the supply voltage using a digital multimeter and compare it to the required operating voltage of each device.

- **Response Time**
  - **Design Requirement:** The proposed response time for warnings, alarms, and indicator updates shall be one second or less after the PLC detects a change in status.
  - **Verification:** Measure the time between PLC status detection and the corresponding output or interface update.

- **FactoryTalk Optix Interface**
  - **Design Requirement:** FactoryTalk Optix shall display all four tanks, applicable sensor readings, process timers, warnings, alarms, and historical trends.
  - **Verification:** Compare the displayed information to the corresponding PLC values.

- **Sensor Fault Detection**
  - **Design Requirement:** The PLC shall identify invalid or unavailable sensor readings and display the corresponding fault in FactoryTalk Optix.
  - **Verification:** Simulate a disconnected or failed sensor and verify that the correct fault appears on the interface.

- **Communication**
  - **Design Requirement:** The PLC and remote I/O modules shall communicate using EtherNet/IP.
  - **Verification:** Confirm that sensor readings and output commands are transferred correctly.

### Constraints

- **Maximum Process Temperature Rating**
  - **Source:** Flexial sensor selection requirements.
  - **Design Requirement:** Sensors exposed to the process environment shall be rated for temperatures of at least 200°F (93.3°C).
  - **Verification:** Review manufacturer datasheets to confirm that the selected sensors meet the temperature requirement.
  - **Justification:** Sensors must withstand high temperatures without failing or providing inaccurate readings.

- **Sensor Selection**
  - **Source:** Flexial sponsor requirements.
  - **Design Requirement:** Three sensor options shall be researched for each measurement application. Each option shall include accuracy, cost, manufacturer, purchasing source, temperature rating, and 4–20 mA compatibility.
  - **Verification:** Review sensor comparison tables and manufacturer datasheets.
  - **Justification:** Comparing multiple sensors helps balance accuracy, reliability, and cost.

- **Chemical Compatibility**
  - **Source:** Flexial chemical safety data sheets, manufacturer specifications, and OSHA 29 CFR 1910.1200.
  - **Design Requirement:** Sensors, protective tubes, and mounting hardware exposed to chemicals shall be compatible with the chemicals, concentrations, and temperatures used in the cleaning process.
  - **Verification:** Compare manufacturer material specifications to the chemical safety data sheets and operating conditions provided by Flexial.
  - **Justification:** Chemical resistance helps prevent corrosion, equipment failure, and employee exposure.

- **Environmental Protection**
  - **Standard:** IEC 60529.
  - **Design Requirement:** Wall-mounted indicator enclosures shall have a proposed minimum protection rating of IP65. Chemical resistance shall also be considered.
  - **Verification:** Review manufacturer enclosure ratings and inspect the installation to confirm that the required protection is maintained.
  - **Justification:** Liquids and chemicals in the cleaning area could damage electrical equipment.

- **Operator Visibility**
  - **Standard:** IEC 60204-1:2016, Section 10.3.1.
  - **Design Requirement:** All four indicator assemblies shall be mounted on the wall above their corresponding tanks and remain visible from normal operator working positions.
  - **Verification:** Inspect all four indicator assemblies from normal operator working positions.
  - **Justification:** Operators need to quickly identify the status of each process timer.

- **Indicator Colors**
  - **Standard:** IEC 60204-1:2016, Section 10.3.2, Table 4.
  - **Design Requirement:** Indicator colors shall have consistent meanings across all four tanks. The proposed green START and red STOP indications shall be reviewed with Flexial for proper use.
  - **Verification:** Operate each process timer and verify that the indicator lights follow the approved color requirements.
  - **Justification:** Consistent indicator colors help prevent operator confusion.

- **Electrical Compatibility**
  - **Source:** Allen-Bradley manufacturer specifications.
  - **Design Requirement:** Field devices shall be compatible with the 24 VDC power supply, 4–20 mA analog inputs, and digital output module ratings.
  - **Verification:** Compare the voltage and current ratings of each device to the selected PLC hardware.
  - **Justification:** Proper electrical compatibility prevents equipment damage and incorrect operation.

- **Electrical Noise**
  - **Source:** Manufacturer wiring and installation requirements.
  - **Design Requirement:** Analog sensor wiring shall be shielded and routed according to manufacturer instructions to reduce electrical interference.
  - **Verification:** Inspect the wiring and monitor sensor readings while nearby electrical equipment is operating.
  - **Justification:** Electrical interference can cause inaccurate sensor readings.

- **Budget**
  - **Source:** Flexial project budget.
  - **Design Requirement:** The cleaning subsystem shall remain within its assigned portion of the overall $40,000–$50,000 project budget. The initial PLC setup is estimated to cost approximately $22,000.
  - **Verification:** Review the completed bill of materials and compare the total project cost to the approved budget.
  - **Justification:** The system must remain affordable while meeting Flexial's requirements.

- **Operator Accessibility**
  - **Design Requirement:** All eight indicator lights shall have text labels. FactoryTalk Optix shall display written statuses along with color indications.
  - **Verification:** Inspect all eight indicator lights and all four tank displays for proper labeling.
  - **Justification:** Operators should be able to understand process statuses without relying only on color.

- **Employee Safety**
  - **Source:** Flexial safety procedures and applicable industrial safety requirements.
  - **Design Requirement:** START and STOP indicator lights shall only indicate process timer status and shall not replace emergency stops or required safety interlocks.
  - **Verification:** Review the electrical schematic and PLC logic to confirm that existing safety functions are not replaced.
  - **Justification:** The cleaning subsystem must not interfere with existing employee safety protections.

- **Process Timing Reliability**
  - **Design Requirement:** Each timing AOI shall provide separate OK, warning, and alarm statuses based on the configured time limits.
  - **Verification:** Test each AOI using known timing values and verify that each status activates at its configured time.
  - **Justification:** Accurate timing helps prevent parts from being processed for incorrect amounts of time.

- **Indicator Reliability**
  - **Design Requirement:** The green START and red STOP lights for each tank shall not illuminate at the same time during normal operation.
  - **Verification:** Test each process timer through its operating states and verify that conflicting indicator statuses do not occur.
  - **Justification:** Conflicting indicators could cause operators to misunderstand the process status.

- **Power Failure**
  - **Design Requirement:** A loss of indicator power shall turn off the indicator lights. After power is restored, the process timer status shall be checked before normal indications resume.
  - **Verification:** Disconnect and restore power and verify the indicator and timer response.
  - **Justification:** Operators should not receive incorrect process information after a power failure.

- **Communication Failure**
  - **Design Requirement:** A loss of communication shall be identified by the PLC or FactoryTalk Optix. Outdated sensor readings shall not be displayed as valid measurements.
  - **Verification:** Disconnect the network connection and verify that the system identifies the communication failure.
  - **Justification:** Operators should not make decisions based on outdated information.

- **Spare I/O Capacity**
  - **Design Requirement:** The proposed design shall use an eight-channel analog input module and a sixteen-channel digital output module, subject to final sensor selection.
  - **Verification:** Review the final PLC input and output assignments and confirm that sufficient channels are available.
  - **Justification:** Spare channels allow Flexial to add equipment in the future.

- **Tank Identification**
  - **Design Requirement:** All four tanks, indicator assemblies, sensor connections, and FactoryTalk Optix displays shall have matching identification labels.
  - **Verification:** Compare equipment labels to the electrical schematic, PLC assignments, and interface.
  - **Justification:** Proper labeling reduces operator confusion and simplifies maintenance.

- **Maintenance**
  - **Design Requirement:** Sensors, indicator lights, and electrical connections shall remain accessible for maintenance, calibration, and replacement.
  - **Verification:** Review the equipment layout and manufacturer installation instructions.
  - **Justification:** Easy access helps reduce maintenance time and production downtime.

- **Environmental Sustainability**
  - **Design Requirement:** The system shall monitor applicable chemical and water quality measurements to identify unacceptable process conditions.
  - **Verification:** Simulate out-of-range sensor readings and verify that the affected tank is identified.
  - **Justification:** Proper monitoring can help reduce chemical waste, unnecessary water replacement, and rejected parts.

- **Ethical Responsibility**
  - **Design Requirement:** FactoryTalk Optix shall provide accurate process information and clearly identify invalid readings, warnings, alarms, and communication failures.
  - **Verification:** Simulate sensor faults and unacceptable operating conditions and verify that the correct information is displayed.
  - **Justification:** Operators must receive accurate information to make proper decisions.

### Pending Requirements

- Final sensor assignments for each tank.
- Acid tank chemical type, pH range, and concentration limits.
- Acid tank and drying tank operating temperature limits.
- Tap water and distilled water pH limits.
- Distilled water conductivity/TDS limits.
- Chemical concentration and conductivity sensor accuracy.
- Warning thresholds for each sensor.
- Required process time for each tank.
- Process timer warning and alarm settings.
- Exact START and STOP indicator operating conditions.
- Process timer response to sensor alarms and power failures.
- Historical data logging requirements.
- Final cleaning subsystem budget allocation.
- Final enclosure rating and indicator color requirements.
- Confirmation of Duraloom equipment, airflow monitoring, drying oven, and barcode scanning requirements.

## Overview of Proposed Solution - James

Describe the solution and how it will fulfill the specifications and constraints of this subsystem.

## Interface with Other Subsystems - James

Provide detailed information about the inputs, outputs, and data transferred to other subsystems. Ensure specificity and thoroughness, clarifying the method of communication and the nature of the data transmitted.

## 3D Model of Custom Mechanical Components

No custom mechanical components are currently required for the cleaning subsystem. The system will use existing tanks and commercially available sensors, mounting hardware, and electrical enclosures. Therefore, a custom 3D mechanical model is not currently necessary.

## FactoryTalk Optix Interface

FactoryTalk Optix will provide operators with a central interface to monitor the four tanks in the cleaning subsystem: acid, drying, tap water, and distilled water.

The interface will display real-time sensor readings, process timers, remaining process time, and START/STOP indicator statuses for each tank. Warnings will appear when sensor readings approach their operating limits, and alarms will appear when readings fall outside the acceptable range.

Operators will also be able to view historical sensor data and adjust approved process settings. The interface is designed to simplify process monitoring, reduce operator error, and improve overall system reliability.

The proposed interface layout is shown below. Final operating limits and timer settings will be confirmed with Flexial.

![FactoryTalk Optix Interface](images/cleaning-optix.png)

*Figure 1: Proposed FactoryTalk Optix interface for the cleaning subsystem.*

## Buildable Schematic

The electrical schematic shows how the four cleaning tanks connect to the ControlLogix 5580 PLC through the Compact 5000 remote I/O modules.

The sensors will communicate with the PLC using 4–20 mA analog signals. Each tank will have a green START light and a red STOP light mounted on the wall directly above it. These lights will operate using 24 VDC and will be controlled by eight individual digital outputs from the PLC.

The PLC will process sensor readings, monitor process timers, control the indicator lights, and communicate with FactoryTalk Optix through EtherNet/IP.

The schematic will provide a reference for wiring, installation, troubleshooting, and future maintenance. The current drawings are preliminary. Final terminal connections, wire sizes, circuit protection, and physical dimensions will be verified after component selection and before installation.

### Full Physical Layout

The four tanks will be positioned side by side. Each tank will have a wall-mounted enclosure containing one green START indicator and one red STOP indicator.

![Physical Layout](images/cleaning-physical-layout.png)

*Figure 2: Proposed physical layout of the cleaning subsystem.*

### Analog Inputs

The proposed cleaning subsystem will use seven analog inputs to monitor the applicable sensors. The 5069-IF8 analog input module provides eight channels, leaving one spare channel for future expansion.

| Channel | Schematic Tag | Tank | Measurement |
| --- | --- | --- | --- |
| AI0 | PH-101 | Acid | pH |
| AI1 | TT-101 | Acid | Temperature |
| AI2 | CT-101 | Acid | Chemical Concentration |
| AI3 | TT-102 | Drying | Temperature |
| AI4 | PH-102 | Tap Water | pH |
| AI5 | PH-103 | Distilled Water | pH |
| AI6 | TDS-101 | Distilled Water | Conductivity/TDS |
| AI7 | Spare | N/A | Future Expansion |

![Analog Input Schematic](images/cleaning-analog-inputs.png)

*Figure 3: Proposed analog input schematic.*

### Digital Outputs

The cleaning subsystem will use eight digital outputs to control the START and STOP indicator lights. The 5069-OB16 digital output module provides sixteen channels, leaving eight spare outputs for future expansion.

| Channel | Schematic Tag | Tank | Function |
| --- | --- | --- | --- |
| DO0 | PL-101G | Acid | Green START |
| DO1 | PL-101R | Acid | Red STOP |
| DO2 | PL-102G | Drying | Green START |
| DO3 | PL-102R | Drying | Red STOP |
| DO4 | PL-103G | Tap Water | Green START |
| DO5 | PL-103R | Tap Water | Red STOP |
| DO6 | PL-104G | Distilled Water | Green START |
| DO7 | PL-104R | Distilled Water | Red STOP |
| DO8–DO15 | Spare | N/A | Future Expansion |

![Digital Output Schematic](images/cleaning-digital-outputs.png)

*Figure 4: Proposed digital output schematic.*

## Printed Circuit Board Layout

A custom printed circuit board (PCB) is not required for the cleaning subsystem because the system uses commercially available PLC hardware, remote I/O modules, and industrial sensors. All components will be connected using standard industrial wiring and terminal blocks. This eliminates the need for a custom PCB while simplifying installation, maintenance, and future component replacement.

## Flowcharts

The cleaning subsystem is divided into four main flowcharts: overall system operation, sensor monitoring, process timing, and FactoryTalk Optix.

The overall system flowchart shows how the PLC communicates with the four tanks and processes sensor readings and timer information.

The sensor monitoring flowchart shows how the PLC determines whether sensor readings are normal, approaching their operating limits, or outside their operating limits.

The process timer flowchart shows how each tank uses an Add-On Instruction (AOI) to track processing time. The PLC controls the green START and red STOP lights mounted on the wall above each tank.

The FactoryTalk Optix flowchart shows how operators can view sensor readings, process timers, warnings, alarms, and historical data.

Together, these operations will improve process monitoring, reduce operator error, and help maintain consistent cleaning conditions.

### Overall System

![Overall System Flowchart](images/cleaning-overall-flowchart.png)

*Figure 5: Overall cleaning subsystem operation.*

### Sensor Monitoring

![Sensor Monitoring Flowchart](images/cleaning-sensor-flowchart.png)

*Figure 6: Sensor monitoring and alarm logic.*

### Process Timer and START/STOP Indicator Lights

![Process Timer Flowchart](images/cleaning-timer-flowchart.png)

*Figure 7: Process timer and START/STOP indicator control logic.*

### FactoryTalk Optix

![FactoryTalk Optix Flowchart](images/cleaning-optix-flowchart.png)

*Figure 8: FactoryTalk Optix interface operation.*

## Bill of Materials (BOM)

The cleaning subsystem will use industrial sensors, PLC hardware, wall-mounted START/STOP indicator lights, and supporting electrical equipment. All applicable sensors shall provide 4–20 mA signals and withstand process temperatures up to 200°F.

### 1. Sensors

| Equipment | Schematic Tag | Quantity | Unit Price | Total Price |
| --- | --- | ---: | ---: | ---: |
| Acid Tank pH Sensor | PH-101 | 1 | $500 | $500 |
| Acid Tank Temperature Sensor | TT-101 | 1 | $150 | $150 |
| Acid Tank Concentration Meter | CT-101 | 1 | $1,500 | $1,500 |
| Drying Tank Temperature Sensor | TT-102 | 1 | $150 | $150 |
| Tap Water pH Sensor | PH-102 | 1 | $500 | $500 |
| Distilled Water pH Sensor | PH-103 | 1 | $500 | $500 |
| Distilled Water Conductivity/TDS Sensor | TDS-101 | 1 | $1,000 | $1,000 |
| **Subtotal** | | **7** | | **$4,300** |

### 2. START/STOP Indicator Lights

| Equipment | Schematic Tag | Quantity | Unit Price | Total Price |
| --- | --- | ---: | ---: | ---: |
| Green 24 VDC START Indicator | PL-101G through PL-104G | 4 | $25 | $100 |
| Red 24 VDC STOP Indicator | PL-101R through PL-104R | 4 | $25 | $100 |
| IP65 Wall-Mounted Enclosure | ENC-101 through ENC-104 | 4 | $40 | $160 |
| START/STOP Identification Labels | N/A | 8 | $5 | $40 |
| **Subtotal** | | | | **$400** |

### 3. PLC Hardware and Controls

| Equipment | Manufacturer | Part Number | Quantity | Cost Allocation |
| --- | --- | --- | --- | --- |
| ControlLogix 5580 PLC | Allen-Bradley | TBD | 1 Shared | Shared PLC Budget |
| Compact 5000 Remote I/O Adapter | Allen-Bradley | 5069-AENTR | 1 Shared | Shared PLC Budget |
| 8-Channel Analog Input Module | Allen-Bradley | 5069-IF8 | 1 | Shared PLC Budget |
| 16-Channel Digital Output Module | Allen-Bradley | 5069-OB16 | 1 | Shared PLC Budget |
| 24 VDC Power Supply | TBD | TBD | 1 Shared | Shared PLC Budget |
| Industrial Ethernet Switch | TBD | TBD | 1 Shared | Shared PLC Budget |
| FactoryTalk Optix | Rockwell Automation | TBD | 1 Shared | Shared PLC Budget |

The initial PLC hardware setup is estimated to cost approximately $22,000 for the overall project. These components are not included in the cleaning subsystem subtotal to avoid counting them twice.

### 4. Wiring and Installation Materials

| Equipment | Quantity | Unit Price | Total Price |
| --- | ---: | ---: | ---: |
| Shielded Analog Sensor Wiring | 1 Lot | $300 | $300 |
| Indicator Light Wiring | 1 Lot | $150 | $150 |
| Sensor Mounting Hardware | 1 Lot | $300 | $300 |
| Terminal Blocks | 1 Lot | $100 | $100 |
| Fuses and Fuse Holders | 1 Lot | $50 | $50 |
| Conduit and Fittings | 1 Lot | $200 | $200 |
| Cable Glands and Connectors | 1 Lot | $100 | $100 |
| Tank and Wire Identification Labels | 1 Lot | $50 | $50 |
| **Subtotal** | | | **$1,250** |

### 5. Cleaning Subsystem Cost Summary

| Category | Estimated Cost |
| --- | ---: |
| Sensors | $4,300 |
| START/STOP Indicator Lights | $400 |
| Wiring and Installation Materials | $1,250 |
| PLC Hardware and Controls | Included in Shared Budget |
| **Subtotal** | **$5,950** |
| Contingency (10%) | $595 |
| **Total Estimated Cost** | **$6,545** |

### 6. Sensor Selection Requirements

All selected sensors shall meet the applicable requirements below:

- Process temperature rating of at least 200°F.
- Compatible 4–20 mA output signal.
- pH measurement accuracy of ±0.1 pH or better.
- Temperature measurement accuracy of ±2°F or better.
- Chemical compatibility with the assigned tank.
- Compatibility with Compact 5000 analog input modules.

Three sensor options will be compared for each measurement application before final component selection.

### 7. Purchasing Information

Final manufacturer part numbers, distributor part numbers, purchasing links, and confirmed prices will be added once the sensor and electrical component selections are finalized.

All prices in this BOM are preliminary estimates and are subject to change based on final component selection.

## Analysis - James

Deliver a full and relevant analysis of the design demonstrating that it should meet the constraints and accomplish the intended function. This analysis should be comprehensive and well articulated.

## References

1. IEC 60204-1:2016, Safety of Machinery – Electrical Equipment of Machines, Sections 10.3.1 and 10.3.2.

2. IEC 60529, Degrees of Protection Provided by Enclosures.

3. OSHA 29 CFR 1910.1200, Hazard Communication.

4. Rockwell Automation, ControlLogix 5580 Controller Technical Documentation.

5. Rockwell Automation, Compact 5000 I/O Technical Documentation.

6. Rockwell Automation, FactoryTalk Optix Technical Documentation.

7. Rockwell Automation, Studio 5000 Logix Designer Add-On Instruction Documentation.

8. Flexial, Process Requirements and Sponsor Correspondence.

9. Tennessee Technological University, ECE Capstone Design Handbook, 2026.

