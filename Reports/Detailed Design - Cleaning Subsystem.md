# Detailed Design - Cleaning Subsystem

**James Tyler and Nate Wiser**

## Function of the Subsystem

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

## Overview of Proposed Solution 

The proposed Cleaning subsystem will use an Allen-Bradley ControlLogix 5580 PLC with Compact 5000 remote I/O modules to monitor cleaning operations and coordinate the movement of manufactured parts through the required processing steps. The system will collect measurements from field instrumentation, monitor processing durations, identify abnormal operating conditions, and communicate station information to operators through FactoryTalk Optix and wall-mounted indicator lights.

A centralized PLC architecture with distributed I/O was selected to provide consistent monitoring and control throughout the Cleaning subsystem. This arrangement allows each cleaning station to operate independently while sharing common programming functions, including measurement processing, timing, warning and alarm generation, and equipment-status reporting. Compared with installing separate controllers at individual stations, the proposed approach simplifies coordination and maintains compatibility with the industrial control platform selected by Flexial.

### Cleaning Station Operation

The Cleaning subsystem consists of four processing stations, identified as C1 through C4. Each station will use an individual PLC routine to evaluate the applicable operating requirements and track the time spent processing a part.

The first station, C1, performs the initial chemical wash. According to the cleaning requirements identified in Flexial's API98008, Revision AE, the wash requires a minimum processing duration of 15 minutes and a solution temperature above 100°F. The proposed instrumentation will also provide measurements of pH and chemical concentration. Nate's preliminary specifications identify an acceptable pH range of 9–12 and chemical concentration between 1% and 2%, subject to confirmation that these requirements apply to the selected wash solution.

The second station, C2, performs a spray rinse to remove remaining cleaning solution from the manufactured parts. The specified minimum processing duration is two minutes. The PLC will monitor the time spent at this station and notify the operator when the required duration has been reached. Any additional equipment-status or water-flow instrumentation will be incorporated according to the approved I/O requirements.

The third station, C3, performs an immersion rinse with agitation. This station requires a minimum processing duration of 15 minutes. The PLC will monitor the elapsed time and any approved equipment-status signals to determine whether the required processing conditions have been satisfied.

The fourth station, C4, performs the final rinse. The specified requirements include a minimum processing duration of 15 minutes, water temperature above 100°F, and conductivity below 30 µS/cm. The PLC will use the applicable sensor measurements to identify unacceptable operating conditions and provide the necessary operator notifications. Conductivity monitoring will indicate whether the rinse water meets the specified water-quality condition, but it will not independently replace required inspection or verification of the cleaned part.

Following the cleaning sequence, the manufacturing procedure also identifies a drying operation requiring a temperature of 250 ± 25°F and a duration of 15 minutes or until the part is dry. The drying equipment will be coordinated with the applicable process requirements and monitoring interfaces. It will remain distinct from the four Cleaning tanks.

### PLC Programming and Process Timing

The ControlLogix 5580 will execute the Cleaning program using separate station routines and shared control functions. The PLC Detailed Design proposes a modular programming structure that separates input processing, process monitoring, timing, alarm management, equipment control, and data management. This structure allows individual stations to be monitored independently while maintaining consistent control behavior.

Each station will use an independent process timer implemented through a reusable Add-On Instruction (AOI). The AOI will accept the required processing time, start command, reset command, warning time, and alarm time. Time values will be entered in hours, minutes, and seconds.

The AOI will provide total run time, remaining time, OK status, warning status, and alarm status. Individual instances of the instruction will allow multiple stations to operate simultaneously without interfering with one another.

The PLC will distinguish between completing the required processing time and successfully completing the manufacturing operation. Reaching the required time will activate the corresponding completion indication, but the process will not be recorded as successfully completed until the applicable measurements and verification requirements have been satisfied.

The program will also maintain separate operating states for equipment that is idle, ready, processing, awaiting operator action, complete, or experiencing a fault. Following a power interruption, affected processing operations will require the approved recovery procedure rather than automatically restarting.

### Sensor Monitoring and Fault Detection

The Cleaning subsystem will use industrial sensors and transmitters that provide compatible 4–20 mA signals to the Compact 5000 analog input modules. The PLC will convert the received signals into engineering units and compare them with the applicable operating limits.

Measurements outside the approved ranges will generate alarms, while configured warning limits will allow operators to identify conditions approaching an unacceptable range. Instrument faults will be handled separately from actual process-limit violations so that invalid sensor readings are not mistaken for acceptable measurements.

The system will also identify unavailable sensor data and communication interruptions. When a required measurement is invalid, the PLC will prevent it from being used as evidence that the corresponding process requirement has been satisfied.

Final sensor models remain subject to Flexial approval. The instrumentation interfaces will therefore be based on the established measurement, accuracy, temperature, chemical compatibility, and electrical requirements until the final components are selected.

### Indicator Light Operation

Each of the four Cleaning stations will have one green START indicator and one red STOP indicator mounted above the corresponding equipment. The proposed design will therefore require eight indicator lights controlled through eight independent digital outputs.

The indicators will operate from a compatible 24 VDC power supply. Their control logic will be associated with the corresponding process timer and approved operating state.

The PLC will prevent the two indicators at an individual station from being energized simultaneously during normal operation. The final meaning of the START and STOP indications will be coordinated with Flexial's operating procedures and the applicable industrial indicator conventions.

These lights will provide process information only and will not replace emergency-stop equipment, independent safety interlocks, or required electrical isolation procedures.

### FactoryTalk Optix Operator Interface

FactoryTalk Optix will provide the primary operator interface for the Cleaning subsystem. The main overview screen will display the four cleaning stations, allowing operators to review their current operating conditions, processing times, and warning or alarm statuses.

Individual station screens will provide the applicable sensor measurements, configured processing time, elapsed time, remaining time, and active diagnostic information. Historical trends will allow operators to review previous measurements and identify changes in process conditions.

The HMI will also provide access to authorized functions such as starting an approved process, acknowledging alarms, and confirming station transfers. The PLC will verify whether the requested command is permitted under the current operating conditions before executing it.

If a sensor becomes unavailable or communication is interrupted, FactoryTalk Optix will identify the affected measurement rather than continuing to display outdated data as a valid current reading.

### Normal Operating Procedure

A normal cleaning operation will begin when an operator identifies the part or work order and selects the applicable manufacturing process. The PLC will associate the identification information with the corresponding manufacturing record and determine the required processing sequence.

When the part enters a station, the controller will initiate the applicable timing routine following the approved operator or equipment confirmation method. During processing, the PLC will monitor the required measurements and update the operating information displayed through FactoryTalk Optix.

If a measurement exceeds an approved operating limit, the program will generate the required warning or alarm and record the associated process deviation. When the minimum processing duration is reached, the station indicator will notify the operator that the timing requirement has been satisfied.

After the part exits the station, the controller will evaluate the available processing information and required verification results. If the applicable requirements have been satisfied, the manufacturing record will be updated to reflect completion of the step. Otherwise, the process will be identified as incomplete and require the appropriate operator or supervisor action.

### Proposed Implementation

Implementation will begin by configuring the Compact 5000 remote I/O modules and establishing their EtherNet/IP connection to the ControlLogix controller. Each sensor and indicator will be assigned to its corresponding physical I/O channel.

The Cleaning station routines, timer AOI, analog signal processing, and alarm functions will be developed using Studio 5000 Logix Designer. FactoryTalk Optix will then be configured to display the corresponding controller information and provide the approved operator functions.

Each station will undergo independent functional testing before integrated testing of the complete Cleaning subsystem. This will allow sensor communication, timing behavior, indicator responses, and fault-handling functions to be evaluated individually before verifying the complete manufacturing process.


## Interface with Other Subsystems 

The Cleaning subsystem must exchange information with the central PLC control logic, industrial instrumentation, operator interface, part-identification equipment, and manufacturing data communication system. These interfaces allow measurements and processing information to be collected, evaluated, and associated with the correct manufacturing records.

### Sensor and Remote I/O Interface

The Cleaning subsystem will receive process measurements through industrial sensors connected to Compact 5000 remote I/O modules. The selected analog transmitters will provide 4–20 mA signals representing their respective measurement ranges.

The remote I/O modules will communicate with the ControlLogix 5580 controller using EtherNet/IP. The controller will convert the received measurements into engineering units and evaluate them against the configured process requirements.

The existing Cleaning I/O worksheet identifies pH, chemical concentration, and temperature measurements at C1, along with temperature and conductivity measurements at C4. Additional measurements are identified for the Duraloom equipment and drying oven.

These assignments will be used as the preliminary instrumentation baseline while the remaining sensor requirements and equipment scope are finalized.

The PLC will maintain the measurement value, engineering unit, station identification, and validity status associated with each analog input. Invalid measurements will generate an appropriate diagnostic condition rather than being treated as acceptable process values.

The final physical input assignments and transmitter scaling ranges will be documented after the selected instrumentation has been approved.

### PLC Control Logic Interface

The Cleaning subsystem will communicate with the central PLC through station-specific variables and shared process information.

The controller will maintain information about each station's operating conditions, timer status, active manufacturing record, and process deviations. Shared program functions will evaluate this information and determine the applicable process status.

The PLC Detailed Design proposes separating the program into reusable functions for input processing, timing, alarms, equipment control, part identification, and data management.

The Cleaning subsystem will use these functions while maintaining its own operating limits and manufacturing sequence. This approach will allow Cleaning and Passivation to operate concurrently without combining their process measurements or timing information.

The PLC will also distinguish between a completed station timer and a successfully completed manufacturing step. Applicable inspection and verification requirements must be satisfied before the manufacturing record can be marked complete.

### Digital Output and Equipment Interface

The Cleaning subsystem will use digital outputs to operate the wall-mounted station indicators. Each station will require one output for the green START indicator and another for the red STOP indicator, resulting in eight indicator outputs across the four stations.

The outputs will be connected through appropriately rated 24 VDC equipment interfaces. The selected output module must be compatible with the electrical requirements of the indicator assemblies.

Any additional approved equipment-control functions, including valves, pumps, or agitation equipment, will require the corresponding electrical connections and control permissions.

The PLC will evaluate equipment operating conditions and interlocks before executing physical output commands. Normal process controls will remain separate from the equipment's required protective safety functions.

### Human-Machine Interface

FactoryTalk Optix will exchange operating information and authorized commands with the PLC through the approved industrial control network.

The controller will provide process measurements, measurement validity, station identification, elapsed processing time, remaining processing time, warning status, alarm status, and completion information.

FactoryTalk Optix will provide operator commands and required verification information to the controller. The PLC will evaluate these commands according to the current operating state before permitting an action.

The PLC Detailed Design proposes using REAL variables for measurement values, BOOL variables for operating conditions and commands, and appropriate integer and string data types for process information and part identification.

The exact communication settings and tag assignments will be finalized in coordination with the PLC programming team.

### Barcode Scanning and Part Tracking

The barcode scanning interface will provide the part and operator identification information required for manufacturing traceability.

The PLC Detailed Design proposes separate identifiers for the operator, the expected part number, and the scanned part number. The controller will compare this information against the applicable manufacturing record before permitting the corresponding processing update.

Station entry and exit events will allow actual processing durations to be recorded. The PLC will also maintain information about the current processing step, associated measurements, and final completion status.

The barcode scanner's communication protocol remains dependent on the selected hardware and approved integration method. The Cleaning subsystem will use the required identification information without assuming an unapproved scanner connection.

### Interface with Passivation

Cleaning and Passivation will share the central PLC architecture and common programming functions while maintaining separate operating requirements.

The Cleaning subsystem will provide its station and manufacturing completion information to the shared tracking logic. This information will allow the controller to identify when the required Cleaning operations have been completed and what manufacturing step is required next.

The Passivation subsystem will independently evaluate its own chemical concentrations, temperatures, immersion times, rinse conditions, and inspection requirements.

This arrangement allows both processes to use common monitoring and data-management functions without applying the operating limits of one subsystem to the other.

### FlexNet and Epicor Communication

The PLC will organize manufacturing information for transfer to Flexial's existing FlexNet and Epicor systems through the communication subsystem.

The proposed information includes part identification, processing station, entry and exit times, sensor measurements, actual processing durations, alarms, inspection results, and manufacturing completion status.

The communication subsystem will be responsible for transmitting this information using the interface approved by Flexial's IT personnel.

Remote monitoring access will be limited to authorized read-only functions. External users will not be permitted to directly modify PLC control logic, physical equipment outputs, or approved manufacturing requirements.

If the manufacturing data connection becomes unavailable, the controller will identify the communication fault and preserve pending records according to the approved data-management procedure.


## 3D Model of Custom Mechanical Components

No custom mechanical components are currently required for the cleaning subsystem. The system will use existing tanks and commercially available sensors, mounting hardware, and electrical enclosures. Therefore, a custom 3D mechanical model is not currently necessary.

## FactoryTalk Optix Interface

FactoryTalk Optix will provide operators with a central interface to monitor the four tanks in the cleaning subsystem: acid, drying, tap water, and distilled water.

The interface will display real-time sensor readings, process timers, remaining process time, and START/STOP indicator statuses for each tank. Warnings will appear when sensor readings approach their operating limits, and alarms will appear when readings fall outside the acceptable range.

Operators will also be able to view historical sensor data and adjust approved process settings. The interface is designed to simplify process monitoring, reduce operator error, and improve overall system reliability.

The proposed interface layout is shown below. Final operating limits and timer settings will be confirmed with Flexial.

<img width="1671" height="941" alt="image" src="https://github.com/user-attachments/assets/6a8dbf36-2730-4c5e-9be5-1d5443dbe4f3" />



## Buildable Schematic

The electrical schematic shows how the four cleaning tanks connect to the ControlLogix 5580 PLC through the Compact 5000 remote I/O modules.

The sensors will communicate with the PLC using 4–20 mA analog signals. Each tank will have a green START light and a red STOP light mounted on the wall directly above it. These lights will operate using 24 VDC and will be controlled by eight individual digital outputs from the PLC.

The PLC will process sensor readings, monitor process timers, control the indicator lights, and communicate with FactoryTalk Optix through EtherNet/IP.

The schematic will provide a reference for wiring, installation, troubleshooting, and future maintenance. The current drawings are preliminary. Final terminal connections, wire sizes, circuit protection, and physical dimensions will be verified after component selection and before installation.

### Full Physical Layout

The four tanks will be positioned side by side. Each tank will have a wall-mounted enclosure containing one green START indicator and one red STOP indicator.

<img width="1753" height="897" alt="image" src="https://github.com/user-attachments/assets/90ae6b2e-9002-4757-9408-e0d3f6640282" />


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

<img width="1876" height="1250" alt="image" src="https://github.com/user-attachments/assets/df5ee77b-0a48-4a67-be14-225e9c5d6a99" />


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

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/e4bae0ae-b291-4bfc-bd65-06cd8b03ded8" />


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

<img width="2578" height="1926" alt="image" src="https://github.com/user-attachments/assets/6458874c-5f89-4b24-ac6f-1c20769a9e7c" />


### Sensor Monitoring

<img width="1602" height="2244" alt="image" src="https://github.com/user-attachments/assets/38560470-bbb4-4689-a888-8ea37cd0d33c" />


### Process Timer and START/STOP Indicator Lights

<img width="2610" height="2494" alt="image" src="https://github.com/user-attachments/assets/c02d6d00-8caf-4b4c-831b-ec3c8cc5544f" />


### Optix

<img width="2662" height="1864" alt="image" src="https://github.com/user-attachments/assets/5adad20a-6e7a-43b8-9b47-feb3657f42da" />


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

## Analysis 

The proposed Cleaning subsystem was evaluated using engineering calculations, comparison of alternative control architectures, probability-based modeling, and statistical verification planning. The purpose of the analysis is to justify the selected control approach and establish the methods that will be used to evaluate subsystem performance during Capstone II.

### Evaluation of Design Alternatives

Three possible control approaches were considered for coordinating the Cleaning subsystem: manual monitoring with independent timers, individual controllers for each station, and a centralized PLC with distributed I/O.

Manual monitoring would require comparatively little additional control hardware. However, it would depend on operators to track processing durations, monitor measurement instruments, and record manufacturing information. This approach would provide limited centralized fault detection and make consistent part tracking more difficult.

Using separate controllers for each station would provide independent local control, but it would introduce additional hardware and communication requirements. Each controller would need to exchange information with the larger manufacturing system, increasing the complexity of programming and maintenance.

The selected design uses a ControlLogix 5580 PLC with Compact 5000 remote I/O. This arrangement provides centralized processing while supporting independent station monitoring and timing. It also maintains compatibility with the industrial control platform specified by Flexial.

The selected approach was preferred because it reduces programming duplication, supports manufacturing traceability, and allows the cleaning stations to use consistent measurement and alarm-handling methods. The architecture also permits the Cleaning and Passivation processes to operate concurrently while sharing common controller resources.

### Analog Signal Conversion

The Cleaning subsystem will use industrial 4–20 mA transmitters to represent measured process conditions. Each signal must be converted into its corresponding engineering value before comparison with the approved operating limits.

For a linear transmitter, the conversion equation is:

**Y = Ymin + [(I − 4) / 16](Ymax − Ymin)**

Where Y is the calculated process value, Ymin and Ymax represent the configured measurement limits, and I is the measured current in milliamps.

As an illustrative example, consider a pH transmitter configured for a measurement range of 0–14 pH.

At 12 mA:

Y = 0 + [(12 − 4) / 16](14 − 0)

Y = (8 / 16)(14)

**Y = 7.0 pH**

The PLC should therefore display 7.0 pH for an ideal 12 mA input using this configuration.

The PLC Detailed Design also examines an illustrative current-measurement uncertainty of ±0.05 mA. The resulting contribution to pH measurement uncertainty is:

ΔY = (0.05 / 16)(14)

**ΔY = 0.04375 pH**

This contribution is approximately 43.8% of a ±0.1 pH accuracy allowance.

The calculation demonstrates the importance of accounting for electrical measurement uncertainty in addition to the sensor's own accuracy and calibration uncertainty. The final measurement system must therefore be evaluated using the selected transmitter and analog input module specifications.

The numerical values in this example represent assumed instrument characteristics rather than the final approved equipment.

### I/O Capacity Analysis

The existing Cleaning I/O worksheet identifies eight analog measurements associated with C1, C4, Duraloom, and the drying oven.

For an eight-channel analog input module, the required module count can be estimated using:

**Number of modules = Ceiling(Required analog inputs / 8)**

If eight analog inputs are required, one eight-channel module would provide sufficient capacity but no spare inputs.

If two eight-channel modules are installed:

Total analog capacity = 2 × 8 = 16 channels

Spare analog capacity = 16 − 8

**Spare analog capacity = 8 channels**

This calculation is preliminary because the complete C2 and C3 instrumentation requirements have not been approved. The final analog input count must also account for the equipment included within the agreed Cleaning scope.

For the station indicators, four stations will require two lights each:

Required digital outputs = 4 × 2

**Required digital outputs = 8**

If a compatible sixteen-channel output module is selected:

Spare digital outputs = 16 − 8

**Spare digital outputs = 8 channels**

These calculations include only the proposed indicator outputs. Any additional controlled equipment will require corresponding output assignments and must be included in the final hardware sizing.

### Process Timing Analysis

The Cleaning subsystem will use independent PLC timers to measure actual processing durations.

The PLC Detailed Design identifies the minimum processing times as 15 minutes for C1, two minutes for C2, 15 minutes for C3, and 15 minutes for C4. These times are attributed to Flexial's API98008, Revision AE.

The required timer preset in milliseconds can be calculated using:

**Tpreset = Tminutes × 60 × 1000**

For the two-minute spray rinse:

Tpreset = 2 × 60 × 1000

**Tpreset = 120,000 ms**

For a fifteen-minute wash or rinse:

Tpreset = 15 × 60 × 1000

**Tpreset = 900,000 ms**

The program must distinguish between the minimum required processing duration and the actual exposure time.

A conventional timer configured to stop accumulating at its preset would not independently provide the complete processing duration if a part remained in the equipment after the minimum time had elapsed.

For this reason, the proposed control logic will retain actual processing time information until the part exits the station and the manufacturing record has been updated. The final timer implementation must be verified to ensure that excessive processing durations are not lost.

The timer AOI will also support independent operation so that multiple stations can process different parts without affecting one another.

### Response-Time Analysis

Nate's Specifications and Constraints section proposes that warnings, alarms, and indicator updates occur within one second after the PLC detects a change in status.

The total response time depends on input acquisition, controller scheduling, logic execution, communication with the output modules, and the response of the physical indicator.

The PLC Detailed Design provides preliminary allocations of 50 ms for input acquisition, 50 ms for task scheduling, 25 ms for logic execution, 50 ms for output communication, and 75 ms for the indicator response.

Using these proposed values:

Tresponse = 50 + 50 + 25 + 50 + 75

**Tresponse = 250 ms**

Comparing this estimate with Nate's one-second requirement:

Tmargin = 1000 − 250

**Tmargin = 750 ms**

The proposed response-time budget therefore provides an estimated 750 ms margin relative to the one-second requirement.

This result is based on preliminary timing allocations and does not establish measured performance. The actual response time must be verified using the configured PLC task period, remote I/O update intervals, selected output hardware, and representative operating conditions.

FactoryTalk Optix response time will also be evaluated separately because network and display updates can introduce delays beyond those of the physical indicators.

### Probability-Based Design Decision

An important consideration in the Cleaning subsystem is ensuring that short-duration barcode and operator commands are not missed by the controller.

The PLC Detailed Design evaluates this problem using a periodic sampling model. If command arrival time is uniformly distributed relative to the PLC evaluation interval, the probability of missing a pulse can be estimated using:

**Pmiss = max(0, 1 − Tpulse / Tscan)**

Where Tpulse represents the duration of the command signal and Tscan represents the controller evaluation interval.

For an illustrative 20 ms command pulse and a proposed 50 ms controller task interval:

Pmiss = 1 − 20 / 50

**Pmiss = 0.60 = 60%**

Under these assumptions, a command transmitted as a short unlatched pulse would have a 60% probability of being missed.

This result supports the use of persistent request-and-acknowledgment communication for applicable barcode transactions and operator commands.

Instead of relying on a short command pulse, the request will remain active until the PLC acknowledges it. The program will also identify duplicate transactions to prevent commands from being executed more than once.

This design decision reduces the risk of missed commands without requiring the PLC to execute at an unnecessarily short interval. The probability model represents idealized periodic sampling and must not be interpreted as a measured failure rate for the final equipment.

### Statistical Verification Plan

The Cleaning subsystem will undergo repeated testing to verify sensor processing, timer accuracy, response time, and correct fault handling.

The statistical methods and proposed sample sizes will be established before formal testing, consistent with the Tennessee Tech Capstone Design Handbook.

#### Analog Input Verification

Analog input processing will be evaluated using a calibrated 4–20 mA loop simulator.

Five reference current values will be applied across the configured measurement range, with five readings collected at each value.

The total number of measurements is:

N = 5 × 5

**N = 25 measurements per tested channel configuration**

The measured PLC values will be compared with the values calculated from the analog scaling equation.

The results will include measurement error, mean error, and variation at the selected reference conditions.

This test will verify input processing and scaling. It will not independently establish the accuracy of the physical sensor used in the manufacturing process.

#### pH Measurement Accuracy

Nate's specifications propose that the selected pH instruments have an accuracy of ±0.1 pH units or better.

To establish a preliminary sample size, assume an initial measurement standard deviation of 0.10 pH units and a desired 95% confidence interval half-width of 0.04 pH units for the mean measurement error.

The required sample size can be estimated using:

**n = (zσ / E)²**

Using z = 1.96, σ = 0.10, and E = 0.04:

n = [1.96(0.10) / 0.04]²

n = (4.9)²

n = 24.01

Rounding upward gives a minimum sample size of 25 measurements under these assumptions.

The proposed test will use **30 independently collected measurements per reference condition** for each selected pH instrument.

The measurements will be compared with calibrated reference solutions. The results will include mean error, standard deviation, and a 95% confidence interval for the mean error.

Individual measurement errors and reference uncertainty will also be considered when evaluating the ±0.1 pH requirement. The preliminary variability assumption will be checked before formal testing, and the sample size will be revised if necessary.

#### Timer Accuracy Verification

Timer accuracy will be evaluated using an independent timing reference.

Thirty repeated trials are proposed at representative processing durations. Each trial will compare the elapsed time reported by the PLC with the reference time.

The PLC Detailed Design proposes a timing accuracy target of ±1 second. This remains a proposed engineering requirement until approved by the team and Flexial.

The results will include the mean timing error, standard deviation, and maximum absolute error. Each trial will be evaluated against the final approved timing tolerance.

#### Indicator Response Verification

Indicator response testing will measure the time between the PLC detecting the required status change and the physical indicator responding.

Sixty representative independent trials per station are proposed.

The number of unsuccessful responses can be modeled using a binomial distribution. If the probability of failure in an individual trial is p, the probability of observing zero failures in n independent trials is:

**P(0 failures) = (1 − p)ⁿ**

For zero observed failures, the one-sided 95% upper confidence bound on the failure probability can be calculated as:

**pupper = 1 − 0.05^(1/n)**

For 60 trials:

pupper = 1 − 0.05^(1/60)

**pupper ≈ 0.0487 = 4.87%**

Therefore, if zero failures are observed in 60 independent representative trials, the result provides an upper 95% confidence bound of approximately 4.87% on the failure probability under the tested conditions.

The actual indicator response times will also be recorded and compared with Nate's one-second requirement.

The response-time results will include mean response time, standard deviation, maximum observed response time, and the number of unsuccessful trials.

The confidence bound provides information about reliability but does not replace the requirement that each observed response satisfy the applicable timing limit.

#### Fault Detection and Concurrent Operation

Additional functional testing will evaluate disconnected sensors, invalid analog measurements, communication interruptions, and unsuccessful processing conditions.

Five functional trials are proposed for each defined fault condition. Each trial must produce the required fault indication and response.

Concurrent-operation testing will include at least ten representative scenarios in which multiple cleaning stations operate simultaneously. These tests will verify that the controller maintains separate timing and measurement information for each station.

These tests are intended to demonstrate correct functionality and are not sufficient by themselves to establish a low statistical probability of failure.

### Standards and Safety Analysis

The Cleaning subsystem operates in an environment containing chemical solutions, elevated temperatures, and electrical equipment. The design must therefore maintain clear operator information and avoid interfering with required safety protections.

Nate's Specifications and Constraints section identifies IEC 60204-1:2016, Section 10.3.1, as relevant to the placement and visibility of indicator lights. This influences the proposed installation of the indicator assemblies above their corresponding cleaning stations.

Section 10.3.2 and Table 4 address indicator-color conventions. The proposed green START and red STOP indications must be evaluated to ensure that the selected colors communicate the intended operating conditions appropriately. The final color meanings will be verified against the applicable standard and approved with Flexial.

IEC 60529 is relevant to the environmental protection of electrical enclosures. Nate's current specifications propose a minimum IP65 protection rating for the wall-mounted indicator assemblies. This requirement will influence enclosure selection and the installation of cable-entry components.

The PLC Detailed Design also identifies OSHA 29 CFR 1910.147(b) as relevant to hazardous-energy isolation. Accordingly, the PLC's normal STOP commands and indicator lights will not be treated as substitutes for physical energy-isolating devices during servicing.

IEC 61131-3:2025 is relevant to the selected PLC programming approach, including the use of Ladder Diagram programming. The program will be organized using defined variables, modular routines, and reusable instructions compatible with the selected Rockwell Automation platform.

The final standards review will confirm the applicable clauses and establish the corresponding inspection procedures, calculations, and verification limits. Any claim of compliance must be supported by the selected hardware and completed design documentation.

### Economic, Environmental, and Ethical Considerations

The Cleaning subsystem will use Flexial's specified PLC platform and commercially available industrial instrumentation. This reduces the need to introduce additional controller types and supports standardized maintenance practices.

The modular program architecture will also allow individual station routines and common control functions to be maintained without requiring the entire system to be redesigned.

Monitoring chemical conditions and processing durations may help identify abnormal operations before they result in unnecessary processing, chemical consumption, or rejected parts. These benefits will require operating data before quantitative improvements can be claimed.

Employee safety and manufacturing quality are additional considerations. The system will provide warnings when monitored conditions become unacceptable and will distinguish incomplete processing from successful manufacturing completion.

Maintaining accurate manufacturing records is an ethical responsibility because incorrect completion information could allow parts that have not satisfied the required procedures to progress through manufacturing.

The PLC will therefore preserve applicable process deviations and prevent invalid measurements from being accepted as evidence of successful processing.

### New Engineering Knowledge

The design required additional research into industrial process instrumentation, PLC control systems, reusable programming instructions, and manufacturing communication interfaces.

Understanding 4–20 mA instrumentation was necessary to determine how sensor measurements are represented electrically and converted into engineering units. Reviewing transmitter specifications also demonstrated how measurement range and accuracy can affect the reliability of process monitoring.

Research into Compact 5000 remote I/O and EtherNet/IP communication was necessary to understand how the distributed instrumentation would exchange information with the central controller.

Additional research into reusable Add-On Instructions and PLC timing behavior was required to develop a consistent method for tracking processing durations. The team also investigated how elapsed time could be preserved and evaluated after the required minimum duration had been reached.

Research into barcode tracking and manufacturing data communication was necessary to determine how station measurements, processing durations, and verification results could remain associated with the correct part or work order.

The design was informed by Rockwell Automation technical documentation, Flexial manufacturing requirements, the team's PLC Detailed Design, applicable industrial standards, and the engineering methods described in the Tennessee Tech Capstone Design Handbook.

### Analysis Conclusion

The proposed Cleaning subsystem provides a centralized monitoring and control architecture that supports independent station operation, reusable programming functions, and manufacturing traceability.

The engineering calculations establish methods for converting analog measurements, evaluating I/O capacity, configuring process timers, and estimating response-time performance. The probability-based analysis supports the selection of persistent command acknowledgment, while the statistical verification plan establishes procedures for evaluating measurement accuracy, timing behavior, and system reliability.

Final implementation will depend on the approved sensor selections, electrical interfaces, and equipment operating requirements. These details will be incorporated into the final control configuration and verified through subsystem testing during Capstone 2.

## References

1. Occupational Safety and Health Administration, *Hazard Communication*, 29 CFR 1910.1200.

2. Rockwell Automation, *ControlLogix 5580 Controller Technical Documentation*.

3. Rockwell Automation, *FactoryTalk Optix Technical Documentation*.

4. Flexial Corporation, "General Ultrasonic/Agitation Cleaning," Assembly/Process Instruction API98008, Revision AE, Jan. 18, 2022. Internal manufacturing document.

5. A. Luboniecki, "PLC platform and process-timer AOI," Flexial Corporation, internal sponsor correspondence, undated.

6. Flexial Corporation, "Sensor selection requirements," internal sponsor correspondence, undated.

7. Flexial Capstone Design Team, "Cleaning Subsystem Specifications and Constraints," unpublished team design document, 2026.

8. Flexial Capstone Design Team, "Detailed Design PLC," unpublished Capstone I technical design report, Tennessee Technological University, 2026.

9. Flexial Capstone Design Team, "Cleaning I/O Schedule," internal working document, 2026.

10. Rockwell Automation, *Compact 5000 Analog I/O Modules User Manual*, Publication 5069-UM005. [Online]. Available: [Compact 5000 Analog I/O Modules User Manual](https://literature.rockwellautomation.com/idc/groups/literature/documents/um/5069-um005_-en-p.pdf).

11. Rockwell Automation, "Creating Add-On Instructions," *Studio 5000 Logix Designer Version 39.00 Online Help*. [Online]. Available: [Creating Add-On Instructions](https://www.rockwellautomation.com/en-us/docs/studio-5000-logix-designer/39-00/contents-ditamap/quick-start-steps/creating-add-on-instructions.html).

12. Rockwell Automation, "Retentive Timer On (RTO)," *Studio 5000 Logix Designer Version 39.00 Online Help*. [Online]. Available: [Retentive Timer On (RTO)](https://www.rockwellautomation.com/en-us/docs/studio-5000-logix-designer/39-00/contents-ditamap/instruction-set/timer-and-counter-instructions/retentive-timer-on--rto-.html).

13. Rockwell Automation, "Configure a Periodic Task," *Studio 5000 Logix Designer Version 39.00 Online Help*. [Online]. Available: [Configure a Periodic Task](https://www.rockwellautomation.com/en-pl/docs/studio-5000-logix-designer/39-00/contents-ditamap/studio-5000-logix-designer/tasks--programs--and-routines/tasks/edit-task-properties/configure-a-periodic-task.html).

14. International Electrotechnical Commission, *Programmable Controllers – Part 3: Programming Languages*, IEC 61131-3:2025, 4th ed., 2025. [Online]. Available: [IEC 61131-3:2025](https://webstore.iec.ch/en/publication/68533).

15. International Electrotechnical Commission, *Safety of Machinery – Electrical Equipment of Machines – Part 1: General Requirements*, IEC 60204-1:2016, 2016, Sections 10.3.1 and 10.3.2, Table 4. [Online]. Available: [IEC 60204-1:2016](https://webstore.iec.ch/en/publication/26037).

16. International Electrotechnical Commission, *Degrees of Protection Provided by Enclosures (IP Code)*, IEC 60529:1989+A1:1999+A2:2013. [Online]. Available: [IEC 60529](https://webstore.iec.ch/en/publication/2452).

17. Occupational Safety and Health Administration, "The Control of Hazardous Energy (Lockout/Tagout)," 29 CFR 1910.147. [Online]. Available: [OSHA 29 CFR 1910.147](https://www.osha.gov/laws-regs/regulations/standardnumber/1910/1910.147).

18. National Institute of Standards and Technology, "Exact Binomial Confidence Limits," *Dataplot Reference Manual*, Oct. 5, 2010. [Online]. Available: [Exact Binomial Confidence Limits](https://www.itl.nist.gov/div898/software/dataplot/refman2/auxillar/exacbici.htm).

19. Department of Electrical and Computer Engineering, Tennessee Technological University, *ECE Capstone Design Handbook: A Student Reference Guide for ECE 4961 and ECE 4971*, 2026, pp. 19–23, 25–26, and 28–29.


