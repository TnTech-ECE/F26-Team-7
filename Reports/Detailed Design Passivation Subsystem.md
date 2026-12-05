# Detailed Design – Passivation Subsystem

## Function of the Subsystem

The Passivation subsystem is responsible for monitoring and recording the passivation operations performed on corrosion-resistant stainless-steel components at Flexial Corporation. Its primary purpose is to ensure that each part completes the required passivation process under the operating conditions specified by the applicable manufacturing procedure, while maintaining accurate records of process measurements, elapsed time, and inspection results.

The subsystem consists of the passivation tanks, rinse stations, instrumentation, and interfaces to the central Programmable Logic Controller (PLC). The passivation process supports multiple treatment methods depending on the material, part requirements, and manufacturing specifications. These methods include the processes associated with Tanks F2, F3, F4, F2 with Dichromate, and Citric Acid [API06002 Revision T].

The Passivation subsystem will utilize the Allen-Bradley ControlLogix 5580 PLC and Compact 5000 remote input/output (I/O) architecture described in the PLC detailed design. It will monitor applicable process measurements, including temperature, pH, chemical concentration, and total dissolved solids (TDS). These measurements will be associated with the corresponding part or batch identification obtained through the barcode scanning subsystem.

The subsystem will also maintain records of required passivation verification activities. These include processing duration, visual inspection results, and applicable corrosion test results. The system will distinguish between the completion of a timed process and successful manufacturing acceptance. Upon completion, the Passivation subsystem will provide the associated measurements, processing information, and verification records to the communication subsystem. This information will support Flexial's manufacturing traceability requirements and integration with FlexNet and Epicor.

## Specifications and Constraints

The specifications and constraints of the Passivation subsystem are derived from Flexial's API06002, sponsor requirements, existing PLC architecture, and the overall project objectives.

### Functional Specifications

The Passivation subsystem shall satisfy the following functional requirements.

| ID | Specification | Rationale |
| :--- | :--- | :--- |
| PAS-F01 | The subsystem shall identify each operator and part or batch through the barcode scanning interface. | Maintain manufacturing traceability. |
| PAS-F02 | The subsystem shall associate the selected passivation method with the applicable part identification and manufacturing requirements. | Ensure the appropriate process requirements are applied. |
| PAS-F03 | The subsystem shall acquire available temperature, pH, concentration, and rinse-water measurements from connected instrumentation. | Maintain information about operating conditions. |
| PAS-F04 | The subsystem shall transmit data collected from instrumentation to the main PLC system. | Provide meaningful measurement information. |
| PAS-F05 | The subsystem shall identify invalid or unavailable sensor readings and prevent unreliable measurements from being treated as valid process data. | Verify that incorrect data is excluded and noted. |
| PAS-F06 | The subsystem shall maintain an independent processing timer for each applicable station. | Accurate document processing durations. |
| PAS-F07 | The subsystem shall record actual processing times and applicable temperature measurements. | Provide records demonstrating that operating requirements were monitored. |
| PAS-F08 | The subsystem shall monitor the final rinse TDS measurement against the 200-ppm requirement. | Verify the applicable final rinse water quality requirements. |
| PAS-F09 | The subsystem shall transmit records of chemical concentration verification results and applicable operator-entered measurements. | Support the process verification requirements established by Flexial. |
| PAS-F10 | The subsystem shall provide operators with process status, warnings, alarms, and required verification of information. | Improve process visibility and operator awareness. |
| PAS-F11 | The subsystem shall record applicable visual inspection and corrosion verification results. | Support passivation effectiveness verification. |
| PAS-F12 | The subsystem shall associate process measurements and inspection results with the corresponding part or batch identification. | Maintain complete manufacturing records. |
| PAS-F13 | The subsystem shall distinguish completed processing timers from completed manufacturing acceptance requirements when a batch is scanned as done. | Prevent incomplete processes from being recorded as successful. |

### Passivation Process Specifications

Flexial's API06002 document establishes the operating requirements for the different passivation methods. [1]

| Passivation Method | Bath Temperature | Immersion Duration |
| :--- | :--- | :--- |
| Tank F2 | 120-140 °F | 25-30 Minutes |
| Tank F3 | 70-90 °F | 30 Minutes minimum |
| Tank F4 | 120-130 °F | 30 Minutes minimum |
| F2 with Dichromate | 120-130 °F | 25-30 Minutes |
| Citric Acid | Below 100 °F | 30 Minutes minimum |

- The applicable processing requirements shall be selected according to the methods approved by manufacturing documentation for each type of part.
- The subsystem shall record actual processing duration and applicable temperature measurements. Chemical concentration verification shall follow the approved Flexial process documentation. Manual verification of results shall be available for recording where the approved procedure requires it.

### Rinse and Drying Specifications

Following passivation, parts must complete the applicable rinsing and drying requirements [1].

| Processing Station | Required Operation | Monitoring Requirement |
| :--- | :--- | :--- |
| Rinse Tank R1 | Spray rinse using water | Process completion record |
| Rinse Tank R2 | Immersion rinse using water | Applicable temperature and process measurement |
| Rinse Tank R3 | Final immersion rinse using deionized water | TDS below 200 ppm |
| Drying | Air or blow drying | Dryness Confirmation |

- The subsystem shall maintain the final rinse tank's TDS measurement and distinguish an acceptable measurement from a measurement outside the established requirement.
- Drying completion shall be recorded before the subsystem proceeds to final inspection.

### Inspection and Verification Specifications

- The subsystem shall accommodate the following verification activities [1]:
  - Visual inspection of processed parts.
  - Copper sulfate corrosion testing, when permitted by the applicable part requirements.
  - Water immersion corrosion testing when specified or required.
- The visual inspection requirements include the absence of stains, rust, etching, pitting, smutting, frosting, dimensional changes, and other chemical attack. Loss of temper color is acceptable. Copper sulfate testing is identified as the preferred verification method because of its shorter testing time. However, it is not permitted for food-processing parts and is not recommended for 400-series stainless steel. Water immersion testing is an alternative verification method [1].
- The subsystem shall provide a means of recording the required sample quantities and verification results. Final acceptance shall remain dependent on the applicable inspection and quality requirements.

### Performance Specifications

| ID | Specification | Rationale |
| :--- | :--- | :--- |
| PAS-P01 | The subsystem shall maintain independent processing timers for applicable passivation stations. | Prevent interference between multiple processes. |
| PAS-P02 | The subsystem shall record process measurements and status information throughout the applicable operation. | Maintain accurate manufacturing records. |
| PAS-P03 | The subsystem shall identify invalid sensor measurements before using them in process evaluations. | Improve measurement reliability. |
| PAS-P04 | The subsystem shall retain incomplete and unsuccessful process information. | Maintain manufacturing traceability. |

### Design Constraints

| Constraint | Description | Design Impact |
| :--- | :--- | :--- |
| Existing PLC Architecture | The subsystem must integrate with the selected Allen-Bradley PLC architecture. | Instrumentation must be compatible with the approved I/O configuration. |
| Analog Signal Compatibility | Industrial sensors are expected to provide 4–20 mA signals where applicable. | Sensors requiring intermediate transmitters must include those devices in the instrumentation design. |
| Chemical Compatibility | Instrumentation must be appropriate for its assigned industrial environment. | Sensor selection requires manufacturer compatibility documentation and Flexial approval. |
| Existing Manufacturing Procedures | Passivation operations must follow Flexial's mandatory standards and applicable part documentation. | The system cannot independently change manufacturing acceptance requirements. |
| Process Traceability | Every recorded operation must be associated with the correct part or batch. | Barcode identification and data storage are required. |
| Quality Verification | Completed processing time does not establish passivation effectiveness. | Inspection and corrosion verification must be incorporated into process records. |
| Safety | The system must operate within Flexial's approved industrial safety procedures. | Normal process monitoring must remain separate from independent safety and hazardous energy protection systems. |
| Economic | The design should reuse the existing instrumentation architecture wherever possible. | Avoid unnecessary hardware duplication. |

### Standards and Safety Constraints

The following standards and manufacturing documents influence the Passivation subsystem design.

| Standard or Procedure | Application to the Design |
| :--- | :--- |
| AMS2700 | Establishes passivation requirements for corrosion-resistant steel parts. Process type and inspection class determine applicable requirements. Parts must have their data accurate, and each part must have its data tied to the correct batch code [2]. |
| ASTM A967 | Establishes chemical passivation treatment requirements and applicable verification methods. Batches are required to be verified as proper and correct to pass [3]. |
| ASTM A380 | Complementary standard to ASTM A967. Ensures that the process and execution of passivation and rinsing in the passivation room are done correctly. This will require that parts are visually inspected properly and effectively, and the PLC cannot determine a part or batch as "Passed" without proper verification [4]. |
| Flexial API06002 Revision T | Establishes the specific passivation methods, process requirements, inspection procedures, and documentation requirements used by Flexial. |

The passivation subsystem shall support the implementation of these requirements through measurement recording, process monitoring, and inspection of traceability.

## Overview of Proposed Solution

The proposed Passivation subsystem will utilize the PLC architecture to monitor processing conditions, maintain manufacturing records, and support operator verification activities. The subsystem will communicate with industrial sensors installed at the applicable passivation tanks and rinse stations. Analog measurement information will be acquired through the Compact 5000 remote I/O system and transmitted to the ControlLogix 5580 PLC through the proposed EtherNet/IP network.

The proposed design consists of the following functional components:

1. **Part Identification and Process Selection**
The operator will scan the operator for identification and part identification information. The PLC will compare the scanned part number against the expected part number received through the manufacturing workflow. Once the identification is validated, the applicable passivation requirements will be associated with the part or batch.
2. **Process Measurement and Monitoring**
The PLC will acquire the available measurements from the connected industrial instrumentation. These measurements include temperature, pH, chemical concentration verification, final rinse total dissolved solids, and final rinse conductivity, where applicable. Each measurement will be converted into its corresponding engineering unit and evaluated for signal validity.
3. **Process Timing and Status**
The PLC will maintain independent timers for applicable processing stations. The timing architecture will use the reusable process timer Add-On Instruction (AOI) described in the PLC detailed design. The AOI will maintain the following information: Input, Output, Set Time, Total Run Time, Reset, Remaining Time, Start, OK Status, Warning Time, Warning Status, Alarm Time, and Alarm Status. This allows the Passivation subsystem to use the same timer architecture as the cleaning subsystem.
4. **Final Rinse Verification**
The PLC will monitor the final rinse TDS measurement associated with R3. The system will identify whether the measurement satisfies the requirement established by API06002 and record the corresponding result.
5. **Inspection and Manufacturing Records**
Following completion of the process, the HMI will provide the operator with the applicable inspection and verification fields. The operator or authorized quality personnel will enter the required inspection results. These results will be associated with the original part identification and saved as part of the manufacturing record. The subsystem will not identify a part as successfully accepted solely because the processing timer has completed. The proposed architecture focuses on monitoring, verification, and traceability. The automatic chemical adjustment, draining, and reconcentration functions mentioned in the conceptual design remain outside the finalized implementation scope until Flexial's process and safety engineering personnel approve their requirements and protective architecture.

## Interface with Other Subsystems

The Passivation subsystem will communicate with the PLC, industrial instrumentation, barcode scanning subsystem, HMI, and communication subsystem. The interfaces will follow the proposed structure established in the PLC detailed design.

### 1. Sensor and Instrumentation Interface

Industrial sensors will provide measurement information to the PLC through the Compact 5000 remote I/O system. The current PLC I/O table identifies the following preliminary passivation-related measurement interfaces.

| Station | PLC Tags | Measurement | Signal |
| :--- | :--- | :--- | :--- |
| F1 | `F1pH`, `F1Temp`, `F1Conc` | pH, temperature, concentration | 4-20mA |
| F2 | `F2pH`, `F2Temp`, `F2Conc` | pH, temperature, concentration | 4-20mA |
| F3 | `F3pH`, `F3Temp`, `F3Conc` | pH, temperature, concentration | 4-20mA |
| F4 | `F4pH`, `F4Temp`, `F4Conc` | pH, temperature, concentration | 4-20mA |
| R2 | `R2Temp`, `R2pH` | pH, temperature | 4-20mA |
| R3 | `R3Temp`, `R3pH`, `R3TDS`, `R3Conductivity` | pH, temperature, TDS, conductivity | 4-20mA |
| Brightdrip | `BrightdippH`, `BrightdipConc` | pH, concentration | 4-20mA |

These are preliminary project I/O assignments rather than a final allocation of passivation instruments. F1 and Brightdip require confirmation of their relationship to the passivation subsystem. In particular, the current project documentation associates F1 with pickling rather than the  passivation process.

The corresponding engineering units and PLC data types are:

| Measurement | Engineering Unit | PLC Data Type |
| :--- | :--- | :--- |
| pH | pH | REAL |
| Temperature | °F | REAL |
| Chemical Concentration | Applicable concentration basis | REAL |
| TDS | ppm | REAL |
| Conductivity | µS/cm | REAL |
| Measurement Validity | True/False | BOOL |

Final sensor ranges, signal scaling, accuracy, and physical I/O assignments will be determined after the instrumentation models and PLC modules are confirmed.

### 2. PLC and Equipment Interface

The PLC will coordinate the Passivation subsystem through the established control architecture. The primary controller and remote I/O are currently identified as:

* Allen-Bradley ControlLogix 5580 PLC
* Allen-Bradley Compact 5000 remote I/O
* Proposed EtherNet/IP communication

The subsystem will provide process status and applicable operating information to the PLC. The PLC will evaluate the received information and maintain the corresponding process state. Equipment-specific control commands will remain subject to approved interface definitions, equipment documentation, and Flexial's safety requirements.

### 3. Barcode Scanning and Part Validation Interface

The Passivation subsystem will use the barcode scanning interface to associate each operation with the correct manufacturing record.

| Description | Proposed PLC Tag | Data Type | Direction |
| :--- | :--- | :--- | :--- |
| Operator Identification | `Operator_ID` | STR/INT | Input |
| Expected Part Number | `Job_Part_Number` | INT | Input |
| Scanned Part Number | `Scanned_Part_Number` | INT | Input |
| Part Validation | `Part_Correct` | BOOL | Output |

The PLC will compare the scanned part number against the expected part number. The validated identification will remain associated with the part or batch throughout the passivation operation.

### 4. Human-Machine Interface

The HMI will provide the primary operator interface for monitoring the Passivation subsystem.

The proposed interface will display:

* Current part and batch identification.
* Operator identification.
* Selected passivation process.
* Current processing station.
* Temperature measurements.
* pH measurements.
* Available concentration verification results.
* Final rinse TDS measurements.
* Elapsed processing time.
* Remaining processing time.
* Process warnings and alarms.
* Inspection and corrosion verification status.
* Final manufacturing status.

The HMI will also provide fields for entering applicable manual verification results and acknowledging process notifications. Operator permissions will be maintained according to the overall PLC and HMI architecture. Process acceptance information will not be modifiable through unauthorized operator actions.

### 5. Communication Interface

The Passivation subsystem will provide manufacturing records to the communication subsystem for integration with FlexNet and Epicor.

The information transferred will include:

| Information | Proposed Data Type |
| :--- | :--- |
| Part Identification | STRING |
| Operator Identification | STRING |
| Manufacturing Process | DINT |
| Passivation Station | DINT |
| Process Entry Timestamp | Timestamp |
| Process Exit Timestamp | Timestamp |
| Temperature Measurements | REAL |
| pH Measurements | REAL |
| Concentration Verification Results | REAL |
| Final Rinse TDS | REAL |
| Actual Processing Duration | DINT |
| Warning and Alarm Information | Structured Data |
| Visual Inspection Result | BOOL/Structured Data |
| Corrosion Test Result | BOOL/Structured Data |
| Final Process Status | DINT |

The subsystem will store the manufacturing information and make it available through the approved Flexial information systems. Remote manufacturing monitoring will follow the read-only access arrangement described in the PLC detailed design.

### 6. Interface Summary

| Connected Subsystem | Communication Method | Information Direction |
| :--- | :--- | :--- |
| Industrial Sensors | 4–20 mA analog signals | Sensors to PLC |
| Compact 5000 Remote I/O | EtherNet/IP | Bidirectional |
| Barcode Scanning | Digital communication (protocol TBD) | Scanner to PLC |
| HMI | Industrial network | Bidirectional |
| FlexNet/Epicor | Existing manufacturing information interface | Subsystem to enterprise systems |

## 3D Model of Custom Mechanical Components

Not currently applicable.

The existing Passivation subsystem design does not identify any custom mechanical components requiring a new 3D model. Industrial sensors will require appropriate mounting arrangements compatible with the existing tank equipment. Final mounting details will depend on the selected instrumentation and Flexial's approved installation drawings. If custom mounting brackets or sensor supports are required, their dimensions and mounting locations will be established before fabrication.

## Buildable Schematic

The Passivation subsystem will utilize the existing industrial PLC and remote I/O architecture. Individual measurement devices will interface with the PLC through their applicable transmitters or signal-conditioning equipment.

The proposed electrical architecture is:
Industrial Sensor → Signal Transmitter → 4–20 mA Analog Input → Compact 5000 Remote I/O → EtherNet/IP → ControlLogix 5580 PLC.

The PLC will process the measurement values and provide operating information to the HMI and communication subsystem. Barcode identification will be communicated to the PLC through the barcode scanning subsystem. Applicable inspection results will be entered through the approved HMI interface.

A final buildable electrical schematic must include:

* Sensor identification and manufacturer model numbers.
* Transmitter or signal-conditioning equipment.
* Power supply requirements.
* Analog input module identification.
* Physical terminal assignments.
* Signal wiring and grounding.
* Cable and connector identification.
* PLC tag assignments.
* Equipment interface information.

The exact PLC analog input module and channel assignments have not yet been finalized in the supplied project documentation. Therefore, the schematic should remain preliminary until the sponsor confirms the PLC hardware configuration and the final instrumentation selections.

## Printed Circuit Board Layout

Not applicable.

The Passivation subsystem uses industrial sensors and the existing PLC remote I/O architecture rather than a custom electronic circuit board. The instrumentation will interface with standardized industrial input modules. Consequently, a custom PCB is not necessary for the proposed subsystem architecture.


## Flowchart

<img width="808" height="447" alt="image" src="https://github.com/user-attachments/assets/eb66e6c6-7852-468a-85bf-38a5e9a8e0a3" />

The overall process is summarized below:
Start → Select Process → Scan Part → Validate Identification → Verify Measurements → Operator Initiation → Monitor and Record Process → Verify Rinsing → Confirm Drying → Record Inspection → Determine Manufacturing Status → Save Records → End.

---

## Bill of Materials (BOM)

The Passivation subsystem will primarily utilize industrial instrumentation connected to the shared PLC and remote I/O architecture. The following components have been identified through the existing sensor research. These are preliminary candidates, not approved procurement selections.

| Component | Manufacturer | Model | Quantity | Estimated Cost |
| :--- | :--- | :--- | :--- | :--- |
| Temperature Sensor | AutomationDirect | RTD1-C12-03 | 3 | $348 |
| Conductivity/TDS Sensor | Icon Process Controls | C450-G-M-1-M | 1 | $674 |
| pH Sensor | Sensorex industrial pH product family | TBD | 7 | Quote required, Specific model not selected |
| Concentration Sensor | Yokogawa | ISC40G-GS-T1-10 | 1 | $2,800 |
| Transmitter | Yokogawa | FLXA21 | 1 | $2,000 |
| Ultrasonic Immersion Concentration Sensor | SensoTech | Immersion Sensor 40-14 (PFA/ETFE) | 1 | $3,500 |
| LiquiSonic Controller (4–20 mA) | SensoTech | LiquiSonic Controller 20 V10 | 1 | $8,600 |
| Concentration Sensor | Emerson | Rosemount 228 | 3 | $5,100 |

**Total: $23,022 **

This BOM is not final, as some sensors and instrumentation still need their prices verified by vendors, and proper pH sensors that are compatible with the acids found in the passivation process need to be properly priced. Extensive research has identified several automatic titration analyzer options as well, such as full analyzers and NIR (Near infrared) technology. These can automatically measure the exact concentration of the Hydrofluoric acid and Nitric acid in the pickling tank; however, these options are much more costly than the proposed solution, costing upwards of $30K to $40k for a singular measuring point. The final selection of all sensors must remain consistent with the verification methods required by Flexial's and the selection must be verified by Flexial.

The shared PLC hardware, barcode scanner, HMI, and communication equipment are accounted for in their respective subsystem designs.

## Analysis

The proposed Passivation subsystem was evaluated based on its ability to monitor manufacturing conditions, maintain accurate processing records, and support the verification requirements established by Flexial.

### 1. Proposed Architecture

Three general approaches were considered.

| Design Approach | Advantages | Disadvantages |
| :--- | :--- | :--- |
| Manual Monitoring and Recording | Low initial hardware cost and simple implementation. | Increased recording effort and potential transcription errors. Limited integration with manufacturing records. |
| PLC-Based Monitoring and Recording | Centralized measurement acquisition, automated timing, alarms, and manufacturing traceability. | Requires compatible instrumentation, PLC configuration, and integration with the HMI. |
| Fully Automated Process Adjustment | Greater potential for reduced operator intervention. | Requires additional process engineering, approved control requirements, and safety-system validation. |

The PLC-based monitoring and recording approach is selected for the current detailed design. This approach is consistent with existing Cleaning and PLC subsystems. It also allows Flexial to maintain established manufacturing procedures while improving the availability of process information.

### 2. Engineering Calculations

#### Analog Signal Conversion

The industrial instrumentation is expected to use 4–20 mA signals where applicable. The PLC must convert the received current into its corresponding engineering measurement.

The general conversion equation is:

X = X_min + ((I − 4) / 16) × (X_max − X_min)

Where:

* $X$ = Converted engineering measurement.
* $X_{\min}$ = Minimum configured measurement range.
* $X_{\max}$ = Maximum configured measurement range.
* $I$ = Measured input current in mA.

For example, if a hypothetical sensor is configured for a 0–100°F measurement range, a 12-mA signal corresponds to:

X = 0 + ((12 − 4) / 16) × (100 − 0) = 50 °F

This demonstrates the proposed PLC scaling method. Actual measurement ranges will be established from the selected sensor datasheets.

#### Final Rinse TDS Verification

 establishes a maximum final rinse TDS value of 200 ppm. The corresponding measurement evaluation is:

$$	ext{TDS} < 200	ext{ ppm}$$

The PLC will evaluate the incoming measurement only when the corresponding sensor signal is valid. Measurements outside the established requirement will be recorded and identified for operator review.

#### Processing Time Verification

The subsystem will utilize the process timer AOI identified in the PLC design. The difference between the required processing duration and the elapsed duration will be used to determine the remaining processing time.

$$t_{	ext{remaining}} = t_{	ext{required}} - t_{	ext{elapsed}}$$

The actual processing duration will be retained with the associated manufacturing record. Timer completion alone will not establish final passivation acceptance.

### 3. Statistical Analysis and Verification Plan

The Passivation subsystem will be evaluated using measurements collected from future testing. The statistical verification plan will focus on instrumentation of signal accuracy, timer performance, and manufacturing record integrity.

| Test | Sample Size | Acceptance Criterion |
| :--- | :--- | :--- |
| Analog signal scaling | 25 readings | Within approved tolerance |
| Processing timer accuracy | 30 trials | Maximum error ±1 second |
| Manufacturing record completion | 60 cycles | Zero errors nor mistakes within associated records |
| Barcode Validation | 60 trials | Correct identification each trial |
| Invalid sensor handling | 5 trials per fault condition | Invalid signal sends error flag |
| Concurrent station operation | 10 trials | No interference between stations |

The sample sizes are preliminary design targets and must be approved before testing.

#### Probability-Based Design Decision

A binomial probability model will be used to evaluate the reliability of the manufacturing record and identification functions. The proposed test will consist of 60 independent, simulated processing cycles. The test will evaluate whether each cycle correctly associates the part identification, process measurements, processing time, and final status. The probability of observing zero failures in $n$ trials, given an underlying failure probability $p$, is:

$$P(0	ext{ failures}) = (1 - p)^n$$

For 60 successful trials, the one-sided 95% upper confidence bound on the failure probability is:

$$p_{	ext{upper}} = 1 - 0.05^{1/60} approx 0.0487	ext{ or } 4.87\%$$

Therefore, zero failures across 60 independent trials would establish an estimated upper failure-probability bound of approximately 4.87% at the one-sided 95% confidence level. This provides a quantitative verification target for the subsystem's identification and manufacturing record functions. It does not establish the effectiveness of the chemical passivation process or replace Flexial's required quality inspections.

### 4. Safety, Environmental, and Ethical Considerations

The Passivation subsystem operates within an industrial manufacturing environment involving potentially hazardous chemical processes. The design will prioritize accurate process information, operator awareness, and reliable manufacturing records. The system will not bypass Flexial's approved safety procedures or replace independent protective systems. Accurate processing records will support identification of incomplete operations and reduce the likelihood of incorrectly identifying nonconforming parts as acceptable. Improved monitoring and process traceability may also help reduce unnecessary reprocessing, wasted materials, and energy consumption. All testing involving actual production equipment or hazardous processes must receive the required approval. Emergency release/ failsafe valves shall be implemented to drain dangerous chemicals in the event of an emergency.

### 5. Implementation and Design Evaluation

Implementation will begin with final confirmation of the instrumentation requirements and physical PLC I/O configuration.

The following activities will be completed during implementation:

* Confirm passivation tank identification and applicable manufacturing requirements.
* Finalize the industrial sensor selections.
* Confirm the PLC platform and remote I/O configuration.
* Develop the electrical instrumentation schematic.
* Complete the sensor interface and measurement scaling definitions.
* Implement the passivation process timer interface.
* Develop the HMI measurement and verification screens.
* Integrate barcode identification and process of record communication.
* Implement alarm and invalid measurement handling.
* Perform subsystem testing and integration with the main PLC architecture.

The proposed architecture is expected to provide the monitoring, timing, and traceability functions required by the Passivation subsystem. Final compliance will be evaluated through the statistical verification plan, functional testing, and creation of training requirements for the staff intended to interact with the PLC.

## Future Work and Items Requiring Confirmation

There are several specific design details that require additional confirmation with Flexial Corporation and their acquisitions team before physical implementation.

The following items will be addressed during future development:

* **Tank and Process Verification:** Confirm the passivation tank assignments and applicable processing requirements for F2, F3, F4, F2 with Dichromate, and Citric Acid.
* **Sensor Selection:** Finalize the temperature, pH, and chemical concentration instrumentation, including measurement ranges, accuracy, and chemical compatibility.
* **Chemical Concentration Verification:** Confirm the required concentration measurement methods.
* **Final Rinse Monitoring:** Finalize the TDS and conductivity instrumentation required to verify the final rinse water quality.
* **Inspection Requirements:** Confirm the applicable visual inspection and corrosion verification methods for each part type and material.
* **Drying Verification:** Establish how completion of the drying process will be documented and verified.
* **Instrumentation Integration:** Finalize the sensor locations, wiring requirements, and PLC I/O assignments associated with the passivation tanks and rinse stations.
* **Communications:** Flexial has yet to reveal any details for connecting any part of the system with Flexnet or Epicor.

These items will be reviewed by the team and Flexial before procurement and implementation. Final design decisions will be incorporated into the instrumentation selections, electrical schematics, and PLC programming during Capstone II. The completed subsystem must remain consistent with Flexial's  Revision T and applicable manufacturing requirements.

## References

[1] Flexial Corporation, “Passivation of Corrosion Resistant Steel Parts,” API06002, Rev. T, Oct. 14, 2025. 

[2] SAE International, “Passivation of Corrosion Resistant Steels,” SAE AMS2700. [Online]. Available: https://www.sae.org/standards/ams2700-passivation-corrosion-resistant-steels 

[3] ASTM International, “Standard Specification for Chemical Passivation Treatments for Stainless Steel Parts,” ASTM A967/A967M-25, 2025. [Online]. Available: https://compass.astm.org/content-access?contentCode=ASTM%7CA0967_A0967M-25%7Cen-US 

[4] ASTM International, “Standard Practice for Cleaning, Descaling, and Passivation of Stainless-Steel Parts, Equipment, and Systems,” ASTM A380, ASTM International, West Conshohocken, PA, USA. [Online]. Available: https://store.astm.org/a0380_a0380m-25.html 

[5] Tennessee Technological University, Department of Electrical and Computer Engineering, ECE Capstone Design Handbook 2026. Cookeville, TN, USA: Tennessee Technological University, 2026. 
