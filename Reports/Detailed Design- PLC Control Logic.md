# PLC Control Logic — Detailed Design

## Table of Contents

- [Function of the Subsystem](#function-of-the-subsystem)
- [Specifications and Constraints](#specifications-and-constraints)
- [Overview of Proposed Solution](#overview-of-proposed-solution)
- [Interface with Other Subsystems](#interface-with-other-subsystems)
- [3D Model of Custom Mechanical Components](#3d-model-of-custom-mechanical-components)
- [Buildable Schematic](#buildable-schematic)
- [Printed Circuit Board Layout](#printed-circuit-board-layout)
- [Flowchart](#flowchart)
- [Bill of Materials (BOM)](#bill-of-materials-bom)
- [Analysis](#analysis)
- [References](#references)
- [Pending Design Confirmations](#pending-design-confirmations)

## Function of the Subsystem

The Programmable Logic Controller (PLC) control logic subsystem serves as the central processing and control mechanism for Flexial's cleaning and passivation automation system. The primary function of this subsystem is to collect and interpret information from connected devices, evaluate process conditions, execute control decisions, and communicate relevant information to the other subsystems.

The control logic will be designed for an Allen-Bradley ControlLogix 5580 PLC utilizing Compact 5000 remote I/O modules. \[1\] The PLC will process analog and digital signals received from industrial sensors, operator inputs, and existing equipment. These inputs will be evaluated against predefined process requirements to determine equipment operation, process progression, and system status.

The primary functions of the PLC control logic subsystem include:

- **Input Processing:** Interpret and convert incoming sensor signals into usable engineering values.
- **Process Monitoring:** Evaluate temperature, pH, conductivity, total dissolved solids, and other applicable process variables against established requirements.
- **Process Sequencing:** Coordinate cleaning, pickling, and passivation operations according to Flexial's established manufacturing procedures.
- **Equipment Control:** Generate control signals for applicable heaters, valves, agitation systems, and indicator lights.
- **Process Timing:** Track individual process durations and determine when required processing times have been satisfied.
- **Alarm and Fault Management:** Identify abnormal operating conditions and initiate appropriate notifications and control responses.
- **Operator Interaction:** Exchange information with the Human-Machine Interface (HMI), allowing operators to monitor process conditions, receive instructions, and initiate authorized operations.
- **Part Identification and Traceability:** Associate process measurements and operational status with part identification information received from the barcode scanning subsystem.
- **Data Communication:** Organize and provide process information to the communication subsystem for integration with Flexial's existing FlexNet and Epicor systems.

The control logic will utilize a modular architecture to separate individual processes and control functions. This architecture is intended to simplify implementation, troubleshooting, maintenance, and future expansion into additional manufacturing processes.

The scope of this detailed design focuses on developing the pseudocode, decision-making logic, process sequences, and software interfaces necessary for subsequent implementation in ladder logic. The selection and physical installation of sensors, electrical hardware, barcode scanners, and network infrastructure are addressed by their respective subsystems.

<img width="2824" height="759" alt="image" src="https://github.com/user-attachments/assets/34fcffde-c3b0-4b03-ba67-6a3765f89de2" />



*Figure 1. Overview of the PLC control logic subsystem and its role within the overall Flexial automation system.*

## Specifications and Constraints

The specifications and constraints of the PLC control logic subsystem are derived from Flexial's manufacturing requirements, existing Assembly/Process Instructions (APIs), and the system requirements established during the conceptual design phase. These specifications establish the required functionality, operating limitations, and expected behavior of the PLC program. \[2\]

### Functional Specifications

The PLC control logic shall satisfy the following functional requirements.

| ID | Specification | Rationale |
| --- | --- | --- |
| PLC-F01 | The PLC shall continuously acquire analog and digital input data from connected equipment. | Maintain current information about process conditions. |
| PLC-F02 | The PLC shall convert 4–20 mA sensor signals into their corresponding engineering units. | Provide meaningful measurement values for monitoring and control. |
| PLC-F03 | The PLC shall compare measured process variables against established operating limits. | Identify unacceptable operating conditions. |
| PLC-F04 | The PLC shall associate each part or batch with identification information received from the barcode scanning subsystem. | Maintain manufacturing traceability. |
| PLC-F05 | The PLC shall track the current process and processing step associated with each active part or batch. | Maintain accurate information regarding manufacturing progression. |
| PLC-F06 | The PLC shall record the elapsed processing time at each applicable station. | Verify that required processing durations have been satisfied. |
| PLC-F07 | The PLC shall activate the corresponding station indicator when the required processing time has been reached. | Notify operators when the timed operation is complete. |
| PLC-F08 | The PLC shall evaluate whether the applicable process requirements have been satisfied before identifying a process as complete. | Prevent incomplete or nonconforming operations from being recorded as successful. |
| PLC-F09 | The PLC shall generate warnings and alarms when monitored parameters are outside their approved operating limits. | Notify operators of abnormal process conditions. |
| PLC-F10 | The PLC shall exchange operating information and authorized commands with the HMI. | Provide centralized monitoring and operator interaction. |
| PLC-F11 | The PLC shall control applicable heaters, valves, agitation systems, and indicator lights through the assigned outputs. | Coordinate equipment operation with process requirements. |
| PLC-F12 | The PLC shall provide part identification, measurements, processing times, and process status to the communication subsystem. | Support integration with FlexNet and Epicor. |
| PLC-F13 | The PLC shall prevent incomplete or failed processes from being reported as successfully completed. | Maintain the integrity of manufacturing records. |
| PLC-F14 | The PLC shall distinguish invalid sensor readings from valid process measurements. | Prevent control decisions from being based on unreliable information. |

### Cleaning Process Specifications

The PLC control logic shall monitor the cleaning process according to the applicable requirements established in Flexial's API98008, General Ultrasonic/Agitation Cleaning, Revision AE \[3\].

| Processing Station | Processing Duration | Operating Requirement |
| --- | --- | --- |
| Tank 1 – Wash | 15 minutes minimum | Temperature above 100°F |
| Tank 2 – Spray Rinse | 2 minutes minimum | Water spray rinse |
| Tank 3 – Immersion Rinse | 15 minutes minimum | Water immersion and agitation |
| Tank 4 – Final Rinse | 15 minutes minimum | Temperature above 100°F and conductivity below 30 µS/cm |
| Drying Oven | 15 minutes or until dry | 250 ± 25°F |

The PLC shall maintain individual processing timers and evaluate the applicable operating conditions for each station. When a required processing duration has been reached, the corresponding indicator shall notify the operator.

The control logic shall distinguish between completion of a processing timer and successful completion of the entire process. A completed timer alone shall not indicate that all manufacturing requirements have been satisfied.

The program shall also accommodate material-specific restrictions, including the prohibition of ultrasonic cleaning for Hamilton/Collins parts specified in API98008.

### Passivation Process Specifications

The PLC shall accommodate the different passivation methods established in Flexial's API06002, Passivation of Corrosion Resistant Steel Parts, Revision T \[4\].

| Passivation Method | Temperature | Immersion Duration |
| --- | --- | --- |
| Tank F2 | 120–140°F | 25–30 minutes |
| Tank F3 | 70–90°F | 30 minutes minimum |
| Tank F4 | 120–130°F | 30 minutes minimum |
| F2 + Dichromate | 120–130°F | 25–30 minutes |
| Citric Acid | Below 100°F | 30 minutes minimum |

The PLC shall use process-specific operating limits and timer settings based on the selected passivation method.

The PLC shall monitor the final rinse tank to determine whether the total dissolved solids (TDS) measurement remains below 200 ppm. When applicable, the program shall accommodate additional rinsing requirements, including the minimum 30-minute immersion rinse duration for Honeywell FM&T parts.

Where chemical concentration verification is required, the control logic shall accommodate approved concentration measurements or verified operator-entered results. Continuous pH measurements shall not independently replace required titration procedures.

Final passivation acceptance shall remain dependent on the inspection and verification requirements established by Flexial.

### Pickling Process Specifications

The PLC shall accommodate the applicable pickling procedures established in API98014, Pickling of Inconel Parts \[5\]; API03013, Pickling of Inconel Weld Preps \[6\]; and API02009, Pickling of Monel Parts \[7\].

| Process | Temperature | Processing Duration |
| --- | --- | --- |
| Inconel diaphragm immersion, first pickling | 140–160°F | 14–16 minutes |
| Inconel diaphragm immersion, subsequent pickling | 140–160°F | 5–15 minutes |
| Inconel component immersion | 140–160°F | 30–33 minutes |
| Inconel weld preparation | Per applicable procedure | 2–3 minutes per application, three applications |
| Monel pickling | 150–170°F | Determined by material sample verification |

The PLC shall accommodate both minimum and maximum processing durations where specified. When a maximum processing duration is reached or exceeded, the system shall notify the operator and record an applicable process deviation.

Where material thickness measurements are required, the PLC shall accommodate the associated verification information and distinguish acceptable, incomplete, and nonconforming processing results.

Processes that require operator inspection, material handling, or manual verification shall not be considered fully automated solely through implementation of the PLC control logic.

### Performance Specifications

The PLC software shall be designed to satisfy the following performance objectives.

| ID | Specification | Rationale |
| --- | --- | --- |
| PLC-P01 | The PLC shall execute its assigned control routines continuously during normal operation. | Maintain process monitoring and equipment control. |
| PLC-P02 | The PLC shall provide updated process measurements and status information to the server interface within the system's proposed one-second update requirement. | Maintain current manufacturing information. |
| PLC-P03 | The PLC shall track processing durations using PLC timing functions rather than relying on operator estimates. | Improve timing consistency and repeatability. |
| PLC-P04 | The PLC shall maintain independent timing information for simultaneously active stations or jobs, as required by the approved workflow. | Prevent interference between concurrent operations. |
| PLC-P05 | The PLC shall execute the required process sequences without skipping mandatory processing steps. | Maintain consistency with established manufacturing procedures. |
| PLC-P06 | The PLC shall provide sufficient processing and memory capacity for the assigned routines and anticipated system expansion. | Support future manufacturing processes. |

Additional numerical requirements for timer accuracy, PLC task execution time, and alarm response latency shall be established during the engineering analysis and verified during subsystem testing.

### Design Constraints

| ID | Constraint | Rationale |
| --- | --- | --- |
| PLC-C01 | The control logic shall be compatible with the Allen-Bradley ControlLogix 5580 PLC and Compact 5000 remote I/O platform. | Maintain compatibility with the hardware specified by Flexial. |
| PLC-C02 | The pseudocode shall be structured to support subsequent implementation in ladder logic. | Maintain consistency with the selected PLC programming approach. |
| PLC-C03 | The PLC program shall utilize a modular architecture. | Simplify troubleshooting, maintenance, and future expansion. |
| PLC-C04 | Physical I/O assignments and software variable definitions shall correspond to the approved system I/O table. | Ensure compatibility between software and hardware subsystems. |
| PLC-C05 | Remote monitoring users shall not be permitted to modify PLC control logic, process parameters, or physical outputs. | Maintain cybersecurity and prevent unauthorized equipment operation. |
| PLC-C06 | Process completion shall not override required inspection or verification procedures. | Prevent nonconforming parts from being identified as acceptable. |
| PLC-C07 | Invalid or unavailable sensor measurements shall initiate a defined fault response rather than being treated as acceptable readings. | Reduce the risk of incorrect control decisions. |
| PLC-C08 | Equipment control commands shall be subject to the applicable operating permissions and interlocks. | Prevent equipment operation under prohibited conditions. |
| PLC-C09 | Restoration of electrical power shall not result in uncontrolled automatic process restart. | Reduce the risk of unintended equipment operation. |
| PLC-C10 | PLC and HMI stop commands shall not be treated as substitutes for physical energy isolation during equipment servicing. | Maintain separation between normal process control and required lockout/tagout procedures. |
| PLC-C11 | Process requirements and acceptance limits shall be protected against unauthorized modification. | Maintain manufacturing consistency and data integrity. |
| PLC-C12 | Changes to established process requirements shall be reviewed and approved before implementation. | Maintain compliance with Flexial's manufacturing procedures. |

### Engineering Standards and Safety Constraints

The PLC programming approach shall be informed by IEC 61131-3:2025, which defines programming languages for programmable controllers, including Ladder Diagram (LD) \[8\]. The pseudocode shall therefore be organized to support translation into ladder logic using defined variables, logical conditions, timers, and modular routines.

The system shall also account for OSHA 29 CFR 1910.147(b), which distinguishes physical energy-isolating devices from normal control-circuit devices \[9\]. The PLC program and HMI shall not represent a software stop command as confirmation that hazardous energy has been physically isolated.

This constraint will be addressed by maintaining a distinction between process shutdown, equipment operating status, and physical energy isolation. Verification will include a review of the control logic, HMI messages, and applicable equipment interfaces.

Due to the presence of hazardous chemicals, elevated temperatures, and electrically operated equipment, the PLC control logic shall not replace independent equipment protection systems or required operator safety procedures.

### Economic, Environmental, and Ethical Constraints

The control logic shall be developed with consideration for Flexial's operating costs, environmental impact, employee safety, and manufacturing quality.

The modular architecture shall allow future manufacturing operations to be incorporated without requiring a complete redesign of the PLC program. Monitoring process conditions and tracking processing durations are intended to reduce unnecessary processing, equipment operation, and material waste.

The system shall preserve the accuracy and integrity of manufacturing records. Failed or incomplete operations shall be identified accordingly, rather than being reported as successful processes.

Operator notifications shall clearly communicate abnormal operating conditions, incomplete processes, and equipment faults. The control logic shall assist operators in following established manufacturing procedures without replacing required professional judgment, inspections, or safety practices.

## Overview of Proposed Solution

The proposed PLC control logic subsystem will utilize a modular programming architecture implemented on the Allen-Bradley ControlLogix 5580 PLC. The program will be responsible for coordinating process monitoring, equipment control, manufacturing traceability, operator interaction, and communication with the other subsystems.

The control logic will be developed using pseudocode to establish the required program behavior before implementation in ladder logic. This approach allows the operating sequences, conditional decisions, data structures, and equipment interactions to be defined and evaluated independently of the final programming implementation.

The proposed solution will utilize a combination of modular control routines, configurable process parameters, and state-based process sequencing. Each manufacturing process will be divided into individual operations with defined entry conditions, operating requirements, completion criteria, and fault responses.

The PLC will continuously monitor connected equipment while maintaining independent process information for active manufacturing operations. This allows the cleaning and passivation systems to operate concurrently without requiring the entire PLC program to wait for an individual process to finish.

### Program Architecture

The PLC program will be separated into individual routines based on their responsibilities. Each routine will perform a defined function and exchange information with other routines through established variables and data structures.

| Program Routine | Primary Function | Associated Requirements |
| --- | --- | --- |
| Initialization | Initialize program variables and establish startup conditions. | PLC-C09 |
| Input Processing | Acquire, scale, and validate analog and digital inputs. | PLC-F01, F02, F14 |
| Process Monitoring | Compare measured values against operating requirements. | PLC-F03, F09 |
| Part Identification | Process barcode information and associate it with manufacturing records. | PLC-F04, F05 |
| Process Configuration | Establish applicable process parameters and operating limits. | PLC-F08, C11, C12 |
| Cleaning Control | Coordinate cleaning operations and processing requirements. | PLC-F05, F06, F08 |
| Pickling Control | Coordinate pickling operations and applicable verification requirements. | PLC-F05, F06, F08 |
| Passivation Control | Coordinate passivation operations and applicable verification requirements. | PLC-F05, F06, F08 |
| Equipment Control | Evaluate and generate permitted equipment control commands. | PLC-F11, C08 |
| Timer Management | Maintain independent process timers and completion indicators. | PLC-F06, F07, P03, P04 |
| Alarm Management | Identify faults, process deviations, and abnormal operating conditions. | PLC-F09, F14, C07 |
| HMI Communication | Exchange process information and authorized operator commands. | PLC-F10 |
| Data Management | Organize manufacturing records and prepare information for external communication. | PLC-F12, F13 |
| Shutdown and Recovery | Coordinate controlled shutdown and recovery from interrupted operations. | PLC-C08, C09, C10 |

Separating the program into individual routines will reduce unnecessary dependencies between control functions and allow each routine to be developed and tested independently. Shared routines, such as analog input processing, timer management, and alarm management, can be reused across multiple manufacturing processes.

This architecture also supports future expansion by allowing additional manufacturing operations to be incorporated without significantly modifying the existing process control routines.

### Program Execution

The main PLC routine will coordinate the execution of the individual control routines. During normal operation, input information will be acquired and evaluated, process conditions will be updated, and output commands will be determined according to the current operating state.

The program will utilize non-blocking execution. Individual process timers will operate independently while the PLC continues to monitor other manufacturing operations, process operator commands, and evaluate equipment conditions.

The general order of program execution will consist of input acquisition, input validation, operator command processing, fault evaluation, process execution, output permission evaluation, and data communication.

Physical output commands will be evaluated against the applicable equipment permissions before being issued. This prevents individual process routines from independently overriding established operating restrictions.

### Data Structures and Process Organization

The PLC program will organize information according to its association with physical equipment, manufacturing processes, and individual parts or batches.

Station-specific information will include sensor measurements, equipment status, operating limits, timer information, and active alarms. Part-specific information will include identification data, the selected manufacturing process, the current processing step, recorded processing durations, and verification results.

Separating station information from part information will allow a manufacturing record to follow a part throughout its processing sequence while maintaining independent monitoring of the physical equipment.

| Data Structure | Information Stored |
| --- | --- |
| Sensor Data | Raw input value, scaled measurement, engineering units, validity, and measurement status. |
| Station Data | Station identification, equipment status, active job association, operating conditions, and timer status. |
| Process Configuration | Required processing steps, minimum and maximum durations, operating limits, and verification requirements. |
| Part or Batch Data | Identification number, selected process, current processing step, processing history, and completion status. |
| Alarm Data | Alarm identification, associated equipment, alarm condition, severity, and acknowledgment status. |
| Equipment Data | Requested operating state, applicable operating permissions, output commands, and available feedback. |
| HMI Data | Operator commands, displayed measurements, process instructions, screen visibility, and status information. |
| Communication Data | Part identification, process measurements, timestamps, verification results, and manufacturing status. |

The process configuration will define the requirements associated with each supported manufacturing process. This allows common control routines to evaluate different processing requirements without requiring an entirely separate program for every material or operation.

Process completion will be determined using the applicable timing requirements, recorded operating conditions, and required inspection or verification results. A completed process timer will not independently establish successful completion of a manufacturing process.

<img width="1033" height="2461" alt="image" src="https://github.com/user-attachments/assets/68fe56c3-da95-443f-b353-d1811fb8277e" />



*Figure 2. Proposed modular PLC program architecture and organization of process control functions.*

### PLC Pseudocode

The proposed PLC program will utilize modular, state-based control logic designed for implementation in ladder logic on the Allen-Bradley ControlLogix 5580. Each active manufacturing job will maintain independent process information and timing data, allowing multiple stations to operate concurrently.

#### 1. Main Program and Initialization

The main program continuously executes the control routines without waiting for individual manufacturing operations to finish.

```txt
PROGRAM Main_PLC

    IF First_Scan THEN

        Initialize system variables
        Clear temporary equipment commands
        Preserve existing manufacturing records
        Inhibit automatic restart

        IF interrupted process detected THEN
            Require operator recovery review
        END IF

    END IF

    CALL Input_Processing
    CALL Part_Tracking
    CALL Process_Configuration
    CALL Timer_Management

    FOR EACH active job

        CASE Process_Type OF

            CLEANING:
                CALL Cleaning_Control

            PICKLING:
                CALL Pickling_Control

            PASSIVATION:
                CALL Passivation_Control

        END CASE

    END FOR

    CALL Process_Verification
    CALL Alarm_Management
    CALL Equipment_Control

    Apply equipment interlocks
    Update physical outputs

    CALL HMI_Communication
    CALL Data_Management

END PROGRAM
```

Automatic operation will only be permitted when required equipment conditions are satisfied, recovery requirements are resolved, and an authorized restart is confirmed.

#### 2. Input Processing

The PLC will acquire, scale and validate sensor measurements before using them for process monitoring or equipment control.

```txt
ROUTINE Input_Processing

    Read digital and analog inputs
    Verify I/O communication

    FOR EACH configured sensor

        IF input signal is valid THEN

            Convert to engineering units if necessary
            Update sensor measurement
            Compare against approved operating limits

        ELSE

            Mark measurement as invalid
            Generate sensor fault

        END IF

    END FOR

    Update equipment feedback
    Update station operating conditions

END ROUTINE
```

For linear 4–20 mA signals requiring software scaling:

$$
Y=Y_{\min}+\frac{I-4}{16}(Y_{\max}-Y_{\min})
$$

Where $I$ is the measured current in milliamperes, $Y_{\min}$ and $Y_{\max}$ are the configured transmitter range limits, and $Y$ is the corresponding engineering value.

Invalid or unavailable measurements shall not be treated as acceptable process values.

#### 3. Part Tracking and Process Sequencing

The PLC will associate manufacturing information with individual parts or batches and select the appropriate processing requirements.

**Part Tracking**

```txt
ROUTINE Part_Tracking

    IF new barcode received THEN

        Validate part identification

        IF scan-in requested THEN

            Create manufacturing record
            Record entry time
            Associate part with manufacturing process

        ELSE IF station transfer confirmed THEN

            Verify previous step completion
            Verify next station availability
            Update part location

        ELSE IF scan-out requested THEN

            Record exit time
            Preserve actual completion status

        END IF

    END IF

END ROUTINE
```

**Process Configuration**

```txt
ROUTINE Process_Configuration

    Identify required process and material
    Select approved manufacturing recipe

    Load processing sequence
    Load operating limits
    Load required processing times
    Load inspection requirements

    IF configuration is invalid THEN
        Inhibit process initiation
        Notify operator
    END IF

END ROUTINE
```

**Common Processing States**

| State | Description |
| --- | --- |
| IDLE | No active process |
| WAITING | Waiting for acceptable conditions |
| READY | Required starting conditions satisfied |
| PROCESSING | Manufacturing operation active |
| AWAITING\_TRANSFER | Required step criteria reached |
| VERIFYING | Inspection or verification required |
| COMPLETE | All process requirements satisfied |
| INCOMPLETE | Process requirements not satisfied |
| FAULT | Abnormal operating condition |
| RECOVERY\_REQUIRED | Interrupted process requiring review |

**Common Station Routine**

```txt
ROUTINE Execute_Process_Step

    IF required operating conditions are satisfied
       AND process initiation is permitted THEN

        Indicate station ready

    END IF

    IF physical process entry is confirmed THEN

        Start station timer
        Record process entry time

        IF entry was not permitted THEN
            Record process deviation
        END IF

    END IF

    IF physical processing is active THEN

        Monitor operating conditions
        Monitor actual processing duration

        IF operating limits are violated THEN
            Record deviation
            Apply approved fault response
        END IF

        IF required processing time is reached THEN
            Activate completion indicator
        END IF

        IF maximum processing time is exceeded THEN
            Generate overexposure alarm
        END IF

    END IF

    IF physical process exit is confirmed THEN

        Stop timer
        Record actual processing duration
        Evaluate step acceptance

        IF step passed AND record is saved THEN
            Advance to next approved step
        ELSE
            Require authorized disposition
        END IF

    END IF

END ROUTINE
```

Each processing station will utilize the common routine with its own operating parameters and timing information.

#### 4. Process Timer AOI

A reusable Add-On Instruction will be developed for monitoring the processing duration of individual tanks and ovens, consistent with the sponsor's proposed timer interface \[1\] and Rockwell Automation's reusable instruction architecture \[10\].

| AOI inputs | AOI outputs |
| --- | --- |
| Set Time | Total Run Time |
| Start | Remaining Time |
| Reset | OK Status |
| Warn Time | Warn Status |
| Alarm Time | Alarm Status |

All time parameters will be represented in hours, minutes and seconds at the operator interface.


**Process Timer Add-On Instruction**

```txt
ADD-ON INSTRUCTION Process_Timer

    Validate timing parameters

    IF Reset requested
       AND processing is inactive
       AND previous timing data is saved THEN

        Reset elapsed time

    END IF

    IF Start AND timing configuration valid THEN
        Accumulate elapsed processing time
    END IF

    Total_Run_Time = Elapsed_Time

    Remaining_Time =
        MAX(0, Set_Time - Elapsed_Time)

    Warn_Status =
        Warning_Enabled AND Elapsed_Time >= Warn_Time

    Alarm_Status =
        Alarm_Enabled AND Elapsed_Time >= Alarm_Time

    OK_Status =
        Timing_Configuration_Valid
        AND Elapsed_Time >= Set_Time
        AND NOT Warn_Status
        AND NOT Alarm_Status

END ADD-ON INSTRUCTION
```

**Timer Management**

```txt
ROUTINE Timer_Management

    FOR EACH configured processing position
        Update independent Process_Timer instance
    END FOR

END ROUTINE
```

The timer will continue accumulating while physical processing remains active, even after the required minimum duration has been reached or a process deviation has occurred. This allows excessive processing durations to be detected.

The exact warning and alarm thresholds and definitions of the status outputs will be confirmed with Flexial.

#### 5. Cleaning Process

The cleaning routine will monitor each station according to the applicable requirements established in API98008.

```txt
ROUTINE Cleaning_Control

    CASE Current_Step OF

        WASH:
            Verify temperature > 100°F
            Set minimum time = 15 minutes

        SPRAY_RINSE:
            Verify spray rinse conditions
            Set minimum time = 2 minutes

        IMMERSION_RINSE:
            Verify agitation conditions
            Set minimum time = 15 minutes

        FINAL_RINSE:
            Verify temperature > 100°F
            Verify conductivity < 30 µS/cm
            Set minimum time = 15 minutes

        DRYING:
            Verify temperature = 225–275°F
            Apply 15-minute or dryness criterion

        INSPECTION:
            Request visual inspection
            Record inspection result

    END CASE

    IF Hamilton/Collins part THEN
        Prohibit ultrasonic operation
    END IF

    CALL Execute_Process_Step

    IF inspection fails or is inconclusive THEN

        IF fewer than two wash cycles completed THEN
            Request repeat cleaning
        ELSE
            Require supervisor review
        END IF

    END IF

END ROUTINE
```

Processing requirements are derived from API98008, Revision AE, pages 2–3. Drawing-specific requirements shall take precedence where applicable.

#### 6. Pickling and Passivation Processes

Pickling and passivation will utilize similar process-sequencing logic with different manufacturing configurations.

**Pickling Control**

```txt
ROUTINE Pickling_Control

    Select approved material-specific recipe
    Verify required initial measurements

    CASE Current_Step OF

        PICKLING:
            Verify bath operating conditions
            Load required exposure time

        MANUAL_APPLICATION:
            Monitor application duration and count

        RINSING:
            Load applicable rinse requirements
            Verify required temperature and water quality

        DRYING:
            Verify required oven conditions

        INSPECTION:
            Request visual inspection
            Request final thickness measurement
            when required

            Evaluate material removal against
            approved acceptance criteria

    END CASE

    CALL Execute_Process_Step

END ROUTINE
```

**Passivation Control**

```txt
ROUTINE Passivation_Control

    Select approved passivation method
    Verify chemical concentration and temperature

    CASE Current_Step OF

        PREPARATION:
            Verify required pre-immersion agitation
            Confirm agitation shutdown when required

        PASSIVATION:
            Load required immersion time
            Monitor bath operating conditions

        RINSING:
            Load applicable rinse requirements

            IF final rinse THEN
                Verify TDS < 200 ppm
            END IF

        DRYING:
            Require dryness confirmation

        INSPECTION:
            Request visual inspection
            Request applicable corrosion test results

    END CASE

    CALL Execute_Process_Step

END ROUTINE
```

Temperature limits, chemical concentration requirements and processing durations will be obtained from the approved configurations defined in the Specifications and Constraints section. This avoids duplicating the same process parameter tables throughout the document.

Material-specific requirements, including Honeywell FM&T rinse durations, Monel sample verification and Inconel weld preparation application counts, shall be included in the appropriate recipes.

Sources: Flexial API98014, API03013, API02009 and API06002.

#### 7. Equipment Control and Alarm Management

Equipment commands will be generated according to process requirements and evaluated against applicable operating restrictions.

**Equipment Control**

```txt
ROUTINE Equipment_Control

    FOR EACH controlled station

        IF heating required
           AND temperature valid
           AND required liquid level acceptable
           AND heating permitted THEN

            Apply approved temperature control

        ELSE

            Inhibit normal heating request

        END IF

        IF authorized fill or drain requested THEN

            Verify applicable valve interlocks
            Prevent conflicting valve operation

        END IF

        IF agitation required AND operation permitted THEN
            Activate agitation
        ELSE
            Deactivate agitation
        END IF

        IF equipment fault or shutdown condition THEN
            Apply approved equipment-specific fault state
        END IF

    END FOR

END ROUTINE
```

**Alarm Management**

```txt
ROUTINE Alarm_Management

    Monitor sensor faults
    Monitor operating limits
    Monitor processing time limits
    Monitor equipment and communication faults

    IF abnormal condition detected THEN

        Generate applicable alarm
        Record affected station and part
        Apply approved fault response

        IF manufacturing requirements violated THEN
            Record process deviation
        END IF

    END IF

    IF authorized reset requested
       AND fault condition resolved THEN

        Clear applicable alarm

    END IF

    IF active alarm THEN
        Activate red stack light

    ELSE IF warning or operator attention required THEN
        Activate yellow stack light

    ELSE IF system ready THEN
        Activate green stack light

    END IF

END ROUTINE
```

Manual operation shall not bypass equipment interlocks. Independent safety systems and hazardous energy isolation procedures will remain separate from normal PLC control logic.

#### 8. Process Verification, HMI and Data Communication

The PLC will evaluate process completion, communicate operating information to the HMI and prepare manufacturing records for external communication.

**Process Verification**

```txt
ROUTINE Process_Verification

    IF all required processing steps passed
       AND required inspections passed
       AND manufacturing records available
       AND no unresolved process deviations THEN

        Mark process COMPLETE

    ELSE IF processing or verification failed THEN

        Mark process INCOMPLETE
        Require authorized disposition

    END IF

END ROUTINE
```

**HMI Communication**

```txt
ROUTINE HMI_Communication

    Read and validate authorized operator commands

    Update displayed sensor measurements
    Update part identification and process status
    Update elapsed and remaining processing time
    Update alarms and operator instructions

    Enable controls according to process state
    Update applicable screen visibility

END ROUTINE
```

**Data Management**

```txt
ROUTINE Data_Management

    Record part identification
    Record process configuration
    Record operating measurements
    Record actual processing durations
    Record alarms and inspection results
    Record final process status

    IF communication available THEN

        Publish manufacturing information
        Make completed records available for transfer

    ELSE

        Preserve pending records
        Notify operator of communication fault

    END IF

    IF record storage unavailable THEN
        Inhibit new jobs requiring unavailable storage
    END IF

    Maintain read-only remote monitoring access

END ROUTINE
```

Manufacturing data will be provided to the communication subsystem for integration with FlexNet and Epicor. A completed timer alone will not establish successful process completion.

**Implementation considerations**

The remaining implementation details—including one-shot events, independent job data, non-blocking execution, approved recipe definitions, exact interlocks, restart handling and timer accuracy—will be resolved during the interface design, analysis and implementation phases. Inspection steps must use verification-based rather than timed completion, and maximum-time violations must remain recorded even after an alarm clears.

## Interface with Other Subsystems

The PLC control logic subsystem serves as the central interface between the cleaning and passivation equipment, industrial sensors, barcode scanning subsystem, human-machine interface (HMI), and external communication subsystem.

Each subsystem will exchange information with the PLC through defined electrical signals or digital communication interfaces. The PLC will process incoming information, evaluate manufacturing requirements, and generate corresponding equipment commands and process status information.

The following interfaces establish the expected information exchange between subsystems. PLC tag names and data types are proposed software interface definitions. Final physical I/O addresses, communication settings, and hardware-dependent parameters will be established using the approved system I/O table and selected equipment.

### 1. Sensor and Instrumentation Interface

The PLC will acquire process measurements through the Compact 5000 remote I/O system. The current passivation I/O table identifies primarily 4–20 mA analog measurement signals. The remote I/O system will communicate measurement information and available diagnostic status to the ControlLogix 5580 PLC through the proposed EtherNet/IP network.

**Passivation Measurement Interfaces**

| I/O Item | Station | Proposed PLC Tags | Signal |
| --- | --- | --- | --- |
| 1–3 | F1 | `F1_pH`, `F1_Temp`, `F1_Conc` | 4–20 mA |
| 4–6 | F2 | `F2_pH`, `F2_Temp`, `F2_Conc` | 4–20 mA |
| 7–9 | F3 | `F3_pH`, `F3_Temp`, `F3_Conc` | 4–20 mA |
| 10–12 | F4 | `F4_pH`, `F4_Temp`, `F4_Conc` | 4–20 mA |
| 13–14 | R2 | `R2_Temp`, `R2_pH` | 4–20 mA |
| 15–18 | R3 | `R3_Temp`, `R3_pH`, `R3_TDS`, `R3_Conductivity` | 4–20 mA |
| 19–20 | Brightdip | `Brightdip_pH`, `Brightdip_Conc` | 4–20 mA |
| 35–36 | Thickness Measurement | `Thickness_In`, `Thickness_Out` | 4–20 mA, pending confirmation |

Interface definitions are preliminary and subject to confirmation.

**Measurement Units and Data Types**

| Measurement | Engineering Unit | PLC Data Type |
| --- | --- | --- |
| pH | pH | REAL |
| Temperature | °F | REAL |
| Chemical Concentration | % by applicable concentration basis | REAL |
| TDS | ppm | REAL |
| Conductivity | µS/cm | REAL |
| Material Thickness | Inches, proposed | REAL |
| Measurement Validity | True/False | BOOL |

The PLC will convert analog signals into their corresponding engineering units and evaluate measurement validity before using the resulting values for process monitoring or control. Final transmitter scaling ranges and physical channel assignments will be established following equipment selection.

The cleaning subsystem will utilize the same input processing architecture, with station-specific tags and measurement parameters defined by the corresponding cleaning I/O table. Manual titration and inspection results will be entered through an approved operator interface where required.

### 2. Cleaning, Pickling and Passivation Equipment Interface

The PLC will generate digital output commands for applicable manufacturing equipment. Commands will be evaluated against the required process conditions and interlocks before being issued.

**Passivation Output Interfaces**

| I/O Item | Equipment | Proposed PLC Tag | Interface |
| --- | --- | --- | --- |
| 21 | Stack Light | `Stack_Light` | Digital |
| 25 | F1 Chemical Dispenser | `F1_Dispenser_Cmd` | Digital |
| 26 | F2 Chemical Dispenser | `F2_Dispenser_Cmd` | Digital |
| 27 | F3 Chemical Dispenser | `F3_Dispenser_Cmd` | Digital |
| 28 | F4 Chemical Dispenser | `F4_Dispenser_Cmd` | Digital |
| 29 | Tank 1 Fill Valve | `Tank1_Fill_Cmd` | Relay |
| 30 | Tank 3 Fill Valve | `Tank3_Fill_Cmd` | Relay |
| 31 | Tank 4 Fill Valve | `Tank4_Fill_Cmd` | Relay |
| 32 | Tank 1 Drain Valve | `Tank1_Drain_Cmd` | Relay |
| 33 | Tank 3 Drain Valve | `Tank3_Drain_Cmd` | Relay |
| 34 | Tank 4 Drain Valve | `Tank4_Drain_Cmd` | Relay |
| 37 | Part Validation Status | `Part_Correct` | Digital |

Interface definitions are preliminary and subject to confirmation.

Each equipment command will utilize a Boolean data type within the PLC control logic. Relay-controlled equipment will be interfaced through appropriately rated hardware. The PLC will prevent conflicting fill and drain commands and evaluate applicable equipment operating restrictions.

Chemical dispenser outputs will be incorporated into the software interface but shall remain inhibited until the applicable chemical handling procedures, control requirements, and equipment interlocks have been approved.

The stack light will provide visual indications of manufacturing status, warnings, and alarms. Station completion indicators will distinguish required processing time completion from successful manufacturing acceptance.

Equipment feedback, heating controls, agitation controls, and other required equipment interfaces will be finalized through coordination with the hardware subsystems.

### 3. Barcode Scanning and Part Validation Interface

The barcode scanning subsystem will provide operator and part identification information to the PLC. This information will be associated with the corresponding manufacturing record throughout the process.

| I/O Item | Description | Proposed PLC Tag | Data Type | Direction Relative to PLC |
| --- | --- | --- | --- | --- |
| 22 | Barcode Operator | `Operator_ID` | STRING | Input |
| 23 | Part Number (Job Packet) | `Job_Part_Number` | STRING | Input |
| 24 | Part Number (Barcode) | `Scanned_Part_Number` | STRING | Input |
| 35 | Thickness In | `Thickness_In` | REAL | Input |
| 36 | Thickness Out | `Thickness_Out` | REAL | Input |
| 37 | Is the Part Correct? | `Part_Correct` | BOOL | Output |

Interface definitions are preliminary and subject to confirmation.

The PLC will compare the scanned part identification against the expected part identification obtained from the job packet. Additional internal PLC tags will maintain the current processing station, processing state, elapsed processing duration, and manufacturing verification status.

Where material thickness verification is required, the PLC will calculate the difference between initial and final material thickness measurements and evaluate the result against the applicable manufacturing requirements.

Part identification validation and final manufacturing acceptance will be maintained as separate logical conditions. Cleaning and passivation acceptance will utilize their respective approved inspection and verification requirements.

The barcode communication protocol and thickness measurement interface will be finalized following hardware selection.

### 4. Human-Machine Interface

The HMI will provide operators with access to process information and authorized equipment controls. Communication between the PLC and HMI will occur through the approved industrial control network.

The PLC will provide operating measurements, process status, alarms, and timing information. The HMI will provide operator commands and required manual verification information.

| Information | Data Type | Direction Relative to PLC |
| --- | --- | --- |
| Sensor Measurements | REAL | Output |
| Measurement Validity | BOOL | Output |
| Part Identification | STRING | Output |
| Current Process and Station | DINT | Output |
| Elapsed Processing Time | DINT | Output |
| Remaining Processing Time | DINT | Output |
| Process Completion Status | BOOL | Output |
| Warning and Alarm Status | BOOL | Output |
| Operator Message Identifier | DINT | Output |
| Control Availability and Visibility | BOOL | Output |
| Start/Stop Commands | BOOL | Input |
| Alarm Acknowledgment and Reset | BOOL | Input |
| Transfer Confirmation | BOOL | Input |
| Manual Verification Results | BOOL/REAL | Input |
| Authorized Process Selection | DINT | Input |

HMI control availability and screen visibility will be determined using the current PLC operating state. The PLC will independently validate operator commands before permitting equipment operation.

Operator controls displayed on the HMI shall not bypass required equipment interlocks or manufacturing acceptance criteria.

### 5. FlexNet and Epicor Communication Interface

The PLC will provide manufacturing information to the communication subsystem for integration with Flexial's existing FlexNet and Epicor systems.

The communication subsystem will be responsible for transferring, storing, and presenting manufacturing information to authorized remote users.

| Information Transferred | Proposed Data Type |
| --- | --- |
| Part or Batch Identification | STRING |
| Manufacturing Process | DINT |
| Current Processing Station | DINT |
| Process Entry and Exit Timestamps | Timestamp, representation TBD |
| Sensor Measurements | REAL |
| Measurement Validity | BOOL |
| Actual Processing Durations | DINT |
| Warning and Alarm Information | Structured Data |
| Inspection and Verification Results | Structured Data |
| Final Manufacturing Status | DINT |
| Successful Process Completion | BOOL |

The PLC will organize manufacturing information by part or batch identification to maintain traceability throughout the processing sequence.

Communication will support the system's proposed requirement for server information to be updated within one second of the corresponding PLC data update.

Remote monitoring access shall be read-only. External users shall not be permitted to modify physical output commands, PLC control logic, manufacturing process requirements, or process verification results.

The specific server communication protocol and integration method will be determined in coordination with the communication subsystem and Flexial's IT personnel.

### 6. Interface Summary

| Subsystem | Communication Method | Information Direction |
| --- | --- | --- |
| Industrial Sensors | 4–20 mA analog current loops | Sensors → PLC |
| Compact 5000 Remote I/O | EtherNet/IP, proposed | Bidirectional |
| Manufacturing Equipment | Digital or hardware-specific I/O | Bidirectional |
| Barcode Scanner | Digital communication, protocol TBD | Primarily scanner → PLC |
| Part Validation | Approved measurement or operator interface | Bidirectional |
| Local HMI | Industrial network, protocol TBD | Bidirectional |
| FlexNet/Epicor Communication | Industrial gateway or approved network interface | PLC → Communication Subsystem |
| Remote Monitoring | Read-only server interface | Server → Remote User |

The defined interfaces will allow each subsystem to be developed and tested independently while maintaining compatibility with the overall PLC control architecture. Final interface definitions will be reviewed by the design team before hardware integration and ladder logic implementation.

## 3D Model of Custom Mechanical Components

Not applicable. The PLC control logic subsystem is software-based and does not require custom mechanical components.

## Buildable Schematic

Not applicable to this individual software design. Electrical schematics for the controller, remote I/O, instrumentation, and equipment interfaces are addressed by the corresponding hardware subsystems. The software interfaces and proposed PLC tags are defined in this document.

## Printed Circuit Board Layout

Not applicable. The proposed control logic will be implemented using commercially available industrial PLC hardware and does not require a custom printed circuit board.

## Flowchart

The following flowchart illustrates the overall decision-making process of the proposed PLC control logic. During each program scan, the PLC acquires and validates input information, updates process timers, and evaluates the status of active manufacturing operations.

The appropriate control routine is selected based on the current manufacturing process. Processing conditions, durations, and verification results are evaluated before determining whether an operation has been successfully completed.

Equipment commands are evaluated against applicable operating permissions and interlocks before physical outputs are updated. The PLC subsequently updates the HMI and manufacturing records before repeating the program scan.

This continuous execution structure allows multiple manufacturing operations to be monitored independently without interrupting the monitoring and control of other stations.


<img width="2894" height="2645" alt="image" src="https://github.com/user-attachments/assets/eed916df-dcdf-421e-9a0c-df16d7bc97f3" />


*Figure 3. Proposed PLC operational flowchart illustrating continuous program execution, manufacturing process evaluation, fault management, and equipment control.*

## Bill of Materials (BOM)

The PLC control logic subsystem is primarily software-based and does not require custom physical components. Therefore, a traditional hardware bill of materials is not applicable to this individual subsystem.

The hardware and software resources required for implementation and verification are identified below.

| Resource | Manufacturer | Quantity | Purpose | Cost Allocation |
| --- | --- | --- | --- | --- |
| ControlLogix 5580 PLC | Allen-Bradley | 1 | Execute PLC control logic | Shared system hardware |
| Compact 5000 Remote I/O | Allen-Bradley | Per system requirements | Interface with sensors and equipment | Shared system hardware |
| Studio 5000 Logix Designer | Rockwell Automation | 1 license or authorized access | Ladder logic development and testing | To be confirmed |
| Engineering Workstation | Existing equipment | 1 | Software development and configuration | Existing resource |
| PLC Test Environment | TBD | 1 | Program verification and functional testing | To be confirmed |

The physical equipment required by the PLC program is included in the corresponding hardware subsystem bills of materials. These components will not be counted again within the PLC software subsystem.

No additional component purchases have been identified specifically for the pseudocode design. Software licensing and testing resource requirements will be confirmed prior to implementation.

## Analysis

The proposed PLC control logic was evaluated based on its ability to satisfy Flexial's manufacturing requirements, provide reliable process monitoring, and support future system expansion. The following analysis establishes the justification for the selected design and the methods that will be used to verify its performance.

### 1. Programming Architecture

Several programming approaches were considered before selecting the proposed modular architecture.

| Approach | Advantages | Disadvantages |
| --- | --- | --- |
| Centralized routine | Simple initial development | Difficult maintenance and expansion |
| Independent process routines | Separation of manufacturing processes | Repeated programming |
| Modular state-based control | Reusable logic, scalability, independent monitoring | Additional state and data management |
| External computer-based control | Flexible programming | Additional communication dependencies |

Modular state-based control was selected because it allows cleaning, pickling, and passivation operations to execute independently while utilizing common input processing, timing, and equipment control routines.

Reusable Add-On Instructions (AOIs) will reduce programming redundancy and simplify the addition of future manufacturing stations. Independent station data will prevent simultaneous operations from interfering with one another.

### 2. Engineering Calculations

**Analog Input Scaling**

For a linear 4–20 mA transmitter, the engineering value is calculated using:

$$
Y=Y_{\min}+\frac{I-4}{16}(Y_{\max}-Y_{\min})
$$

For an illustrative 0–14 pH transmitter:

$$
Y=\frac{I-4}{16}(14)
$$

| Current | Calculated pH |
| --- | --- |
| 4 mA | 0 |
| 8 mA | 3.5 |
| 12 mA | 7 |
| 16 mA | 10.5 |
| 20 mA | 14 |

Assuming a current measurement uncertainty of ±0.05 mA:

$$
\Delta\mathrm{pH}=\pm 0.05\left(\frac{14}{16}\right)=\pm 0.04375\;\mathrm{pH}
$$

This demonstrates the importance of accounting for electrical measurement uncertainty in addition to sensor accuracy and calibration uncertainty. Individual scaling parameters will therefore be configured for each measurement channel.

**Process Timing**

The standard PLC TIMER structure represents time in milliseconds \[11\].

$$
T_{\mathrm{preset}}=T_{\mathrm{minutes}}\times60\times1000
$$

| Required Duration | Timer Preset |
| --- | --- |
| 2 minutes | 120,000 ms |
| 10 minutes | 600,000 ms |
| 15 minutes | 900,000 ms |
| 30 minutes | 1,800,000 ms |

A retentive timing approach is proposed to preserve accumulated processing time until the manufacturing record has been saved. Unlike a non-retentive timer, an RTO retains its accumulated value when disabled. Because an RTO also stops accumulating when its preset is reached, the minimum processing duration will be evaluated separately from the exposure timer's preset to avoid losing overexposure information \[11\]. The final accumulation method and overflow protection remain to be verified.

The timer shall continue monitoring physical exposure beyond the minimum required duration to detect excessive processing times. Unobserved exposure during power interruptions will require operator recovery review.

**PLC Response Time**

A periodic PLC control task with a proposed execution interval of 50 ms will provide 20 control evaluations per second, subject to task scheduling and execution constraints \[12\].

| Response Component | Allocated Time |
| --- | --- |
| Input acquisition | 50 ms |
| Task scheduling | 50 ms |
| Logic execution | 25 ms |
| Output communication | 50 ms |
| Physical indicator response | 75 ms |
| **Total** | **250 ms** |

The team's proposed station indicator response requirement is 500 ms.

$$
T_{\mathrm{margin}}=500-250=250\;\mathrm{ms}
$$

The proposed allocation provides a 50% response-time margin.

**Server Communication**

| Communication Component | Allocated Time |
| --- | --- |
| PLC data publication | 250 ms |
| Network communication | 250 ms |
| Server processing | 250 ms |
| **Total** | **750 ms** |

$$
T_{\mathrm{margin}}=1000-750=250\;\mathrm{ms}
$$

The proposed communication budget supports the one-second server update requirement.

Both timing budgets represent preliminary design allocations rather than measured performance and will require experimental verification.

### 3. Probability-Based Design Decision

Short-duration barcode or operator command signals may occur entirely between successive PLC evaluations.

Assuming uniformly distributed signal arrival times and ideal periodic sampling:

$$
P_{\mathrm{miss}}=\max\left(0,1-\frac{T_{\mathrm{pulse}}}{T_{\mathrm{scan}}}\right)
$$

For a 20 ms command pulse and a proposed 50 ms PLC task interval:

$$
P_{\mathrm{miss}}=1-\frac{20}{50}=0.60
$$

| Pulse Duration | Probability of Missed Detection |
| --- | --- |
| 10 ms | 80% |
| 20 ms | 60% |
| 40 ms | 20% |
| 50 ms | 0% under ideal sampling |

This analysis supports using persistent request-and-acknowledgment communication for barcode transactions and applicable HMI commands. Requests will remain active until acknowledged by the PLC, with duplicate transactions identified to prevent repeated execution.

This approach reduces the risk of missed commands without requiring unnecessarily frequent PLC execution.

### 4. Statistical Analysis and Verification Plan

The proposed PLC design will be evaluated through repeated functional and performance testing.

The team's midterm design establishes a requirement of 20 consecutive successful test cycles. A binomial probability model can be used to determine the upper failure probability bound when zero failures are observed \[13\].

For a one-sided 95% confidence bound:

$$
p=1-0.05^{1/n}
$$

Where n is the number of independent test cycles.

| Successful Trials | Upper Failure Probability Bound |
| --- | --- |
| 20 | 13.91% |
| 30 | 9.50% |
| 60 | 4.87% |

A sample size of 60 representative independent test cycles is proposed because zero failures would establish an upper 95% failure probability bound below 5%.

| Test | Sample Size | Acceptance Criteria |
| --- | --- | --- |
| Timer accuracy | 30 | Absolute error ≤1 s, proposed |
| Station indicator response | 60 | Response ≤500 ms |
| Server communication | 60 | Update latency ≤1 s |
| Process reliability | 60 | Zero programming-related failures |
| Analog scaling | 25 | Within approved measurement tolerance |
| Fault handling | 5 per condition | Correct response in every trial |
| Concurrent station operation | 10 | No unintended interference |

Timer accuracy will be measured against an independent time reference. Indicator and communication latency will be measured using corresponding event timestamps or suitable timing instrumentation. Analog scaling will be evaluated at five current levels with five repeated measurements at each level.

Results will include mean, standard deviation, maximum observed error, and applicable confidence bounds.

Thirty timer trials provide an initial estimate of measurement variability, while 60 reliability and latency trials support binomial confidence analysis of observed failures or deadline violations. Fault and concurrent-operation tests provide functional coverage rather than statistical proof of reliability.

Testing will be conducted during Capstone II using simulated inputs, controlled test equipment, and representative manufacturing operations.

### 5. Standards, Safety and Ethical Considerations

| Standard or Procedure | Design Application | Verification |
| --- | --- | --- |
| IEC 61131-3:2025 | Ladder Diagram programming | Compile and review PLC program |
| OSHA 29 CFR 1910.147(b) | Separate normal process control from hazardous energy isolation | Review stop commands and HMI messages |
| API98008 | Cleaning requirements | Verify operating limits and sequencing |
| API98014, API03013, API02009 | Pickling requirements | Verify recipe selection and processing durations |
| API06002 | Passivation requirements | Verify operating conditions and inspection logic |

The PLC will enforce applicable equipment interlocks, identify invalid measurements, record process deviations, and prevent uncontrolled automatic restart.

Normal PLC control shall not replace independent safety systems or required hazardous energy isolation procedures.

The modular architecture is intended to reduce maintenance costs, while improved monitoring may reduce unnecessary processing, energy consumption, and chemical waste.

Manufacturing records will retain unsuccessful and incomplete processing results to maintain traceability and prevent false acceptance of manufactured components.

### 6. Implementation and Design Evaluation

Implementation will begin with confirmation of the physical I/O assignments, followed by development and testing of the input processing routines, timer AOI, manufacturing sequences, equipment interlocks, and communication interfaces.

Additional engineering knowledge required for this design was obtained through Rockwell Automation programming documentation \[10\], \[11\], \[12\], Flexial manufacturing procedures \[3\]–\[7\], sponsor requirements \[1\], \[2\], applicable safety regulations \[9\], and statistical references \[13\]. The Capstone Design Handbook guides the verification plan and sample size justification \[14\]. The specific probability and statistics coursework reference remains to be identified.

The proposed modular architecture, configurable process requirements, independent timing routines, and preliminary performance calculations support the expected functionality of the PLC control logic.

Final compliance with the established requirements will be determined through functional testing, subsystem integration, and statistical performance verification during Capstone II.

## References

\[1\] A. Luboniecki, “PLC platform and process-timer AOI,” Flexial, internal sponsor correspondence, undated. \[Online\]. Available: [Project email transcription](https://app.notion.com/p/40864db1d8a58187bfd7f3ba495e39c0).

\[2\] Flexial, “Sensor selection requirements,” internal sponsor correspondence, undated. \[Online\]. Available: [Project email transcription](https://app.notion.com/p/40864db1d8a58102a49fc1ea54ef2191).

\[3\] Flexial, “General Ultrasonic/Agitation Cleaning,” Assembly/Process Instruction API98008, rev. AE, Jan. 18, 2022, internal manufacturing procedure.

\[4\] Flexial, “Passivation of Corrosion Resistant Steel Parts,” Assembly/Process Instruction API06002, rev. T, Oct. 14, 2025, internal manufacturing procedure.

\[5\] Flexial, “Pickling of Inconel Parts,” Assembly/Process Instruction API98014, rev. U, Sep. 15, 2025, internal manufacturing procedure.

\[6\] Flexial, “Pickling of Inconel Weld Preps,” Assembly/Process Instruction API03013, rev. N, Oct. 13, 2025, internal manufacturing procedure.

\[7\] Flexial, “Pickling of Monel Parts,” Assembly/Process Instruction API02009, rev. H, Oct. 20, 2025, internal manufacturing procedure.

\[8\] International Electrotechnical Commission, *Programmable Controllers—Part 3: Programming Languages*, IEC 61131-3:2025, 4th ed., May 22, 2025. \[Online\]. Available: [IEC publication page](https://webstore.iec.ch/en/publication/68533). Accessed: Dec. 4, 2026.

\[9\] Occupational Safety and Health Administration, “The control of hazardous energy (lockout/tagout),” 29 CFR 1910.147(b). \[Online\]. Available: [OSHA regulation](https://www.osha.gov/laws-regs/regulations/standardnumber/1910/1910.147). Accessed: Dec. 4, 2026.

\[10\] Rockwell Automation, “Creating add-on instructions,” *Studio 5000 Logix Designer Version 39.00 Online Help*. \[Online\]. Available: [Add-On Instruction documentation](https://www.rockwellautomation.com/en-us/docs/studio-5000-logix-designer/39-00/contents-ditamap/quick-start-steps/creating-add-on-instructions.html). Accessed: Dec. 4, 2026.

\[11\] Rockwell Automation, “Retentive Timer On (RTO),” *Studio 5000 Logix Designer Online Help*, ver. 38.03. \[Online\]. Available: [RTO documentation](https://www.rockwellautomation.com/en-us/docs/studio-5000-logix-designer/38-03/contents-ditamap/instruction-set/timer-and-counter-instructions/retentive-timer-on--rto-.html). Accessed: Dec. 4, 2026.

\[12\] Rockwell Automation, “Configure a periodic task,” *Studio 5000 Logix Designer Version 39.00 Online Help*. \[Online\]. Available: [Periodic task configuration](https://www.rockwellautomation.com/en-pl/docs/studio-5000-logix-designer/39-00/contents-ditamap/studio-5000-logix-designer/tasks--programs--and-routines/tasks/edit-task-properties/configure-a-periodic-task.html). Accessed: Dec. 4, 2026.

\[13\] National Institute of Standards and Technology, “Exact binomial confidence limits,” *Dataplot Reference Manual*, Oct. 5, 2010. \[Online\]. Available: [NIST statistical reference](https://www.itl.nist.gov/div898/software/dataplot/refman2/auxillar/exacbici.htm). Accessed: Dec. 4, 2026.

\[14\] Department of Electrical and Computer Engineering, Tennessee Technological University, *ECE Capstone Design Handbook: A Student Reference Guide for ECE 4961 and ECE 4971*, 2026, pp. 22–23, 26, 28–29.

The internal manufacturing procedures are retained in the project source files. IEC publication scope was verified using the official public listing; full-text clause-level review remains pending.

## Pending Design Confirmations

The following items require additional research, team approval, or consultation with Flexial before final implementation.

### Team Design Decisions

- [ ] Confirm the proposed 50 ms PLC task interval and 25 ms execution time allocation.
- [ ] Confirm the proposed ±1 second timer accuracy requirement.
- [ ] Approve the response-time and communication latency budgets.
- [ ] Approve the statistical testing plan and proposed sample sizes.
- [ ] Confirm barcode and HMI request-and-acknowledgment logic.
- [ ] Determine maximum simultaneous job and station capacity.

### Flexial Confirmations

- [ ] Confirm timer AOI OK, Warn, and Alarm conditions.
- [ ] Determine how physical part entry and exit will be detected.
- [ ] Confirm heater, valve, agitation, and chemical dispenser control methods.
- [ ] Establish equipment interlocks and fault responses.
- [ ] Establish recovery procedures following power interruptions.
- [ ] Resolve discrepancies between manufacturing procedures and team specifications.
- [ ] Confirm final I/O assignments, communication interfaces, and the source/approval status of the supplied passivation I/O schedule.

### Technical Research and Verification

- [ ] Verify applicable IEC 61131-3:2025 clauses.
- [ ] Verify PLC timer behavior and task scheduling specifications.
- [ ] Calculate measurement uncertainty using selected instrumentation.
- [ ] Identify the probability and statistics coursework reference.
- [ ] Confirm PLC development software licensing and testing resources.

All proposed engineering targets remain subject to approval and experimental verification during Capstone II.
