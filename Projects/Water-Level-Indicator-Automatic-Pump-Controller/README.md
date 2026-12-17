 Water Level Indicator and Automatic Pump Controller

Project Overview

The Water Level Indicator and Automatic Pump Controller is a 5V DC electronic system developed to monitor water levels in a storage tank and automatically control a water pump.

The project uses water conductivity probes, Bipolar Junction Transistors (BJTs), LED indicators and relay switching to detect water levels and automate pump operation without requiring a microcontroller or software programming.

The system was designed, assembled and tested as a functional prototype using a breadboard and readily available electronic components.

 Project Objectives

- Develop an electronic system for detecting water levels in a storage tank.
- Provide visual indication of water levels using LEDs.
- Automatically switch the water pump ON when the water level is low.
- Switch the pump OFF when the tank reaches its full level.
- Demonstrate the practical application of transistor switching and relay control.

 System Architecture and Operating Principle

The system operates through electrical conductivity-based water sensing.

Conductive probe electrodes are positioned at different levels inside the water container. When water makes contact with a probe, it completes an electrical path that supplies a small base current to the sensing transistor.

The BC547 transistors operate as electronic switches in the sensing and control stages. Their outputs are used to control the LED indicators and the relay driver circuit.

A 2N2222 transistor drives the 5V relay, which switches the DC water pump.

Main Control Sequence

Water Level Detection → Probe Sensing → BC547 Transistor Switching → 2N2222 Relay Driver → Relay Activation → Pump Control
 Main Electronic Components
 Component Function 

| BC547 transistors - Water-level sensing and control stages 
| 2N2222 transistor- Relay driver 
| Conductive probe electrodes -Detect water presence at different levels 
| 5V relay - Controls the pump switching circuit 
| Red and green LEDs - Visual water-level indication 
| Resistors - Current limiting and transistor biasing 
| Electrolytic capacitors - Signal stabilization 
| Flyback diode - Protects the relay driver from voltage spikes 
| 5V DC motor/pump - Water pumping mechanism 
| Breadboard and jumper wires - Circuit assembly and connections 

 System Operation

The prototype was tested under three water-level conditions:

- **Empty tank:** The low-level LED turns ON, the relay activates and the pump runs.
- **Mid-level:** The low-level LED remains ON, the relay remains activated and the pump continues running.
- **Full tank:** The high-level LED turns ON, the relay deactivates and the pump stops.

This arrangement provides automatic pump control based on the detected water level.

 Testing and Results

The prototype was tested using a 5V DC supply and a water container under controlled laboratory conditions.

The testing confirmed that:

- The circuit detected changes in water level.
- LED indicators responded to the corresponding water-level conditions.
- The pump activated automatically when the tank was empty or at mid-level.
- The pump switched OFF when the tank reached the full level.

Minor LED glow caused by leakage current was observed during testing, but overall system operation was stable and effective.

 Technical Skills Demonstrated

- Electronic circuit design and assembly
- Bipolar Junction Transistor (BJT) applications
- Transistor switching and biasing
- Conductivity-based sensing
- Relay driver circuit implementation
- DC motor control
- Electronic troubleshooting and testing
- Practical automation system development

 Project Documentation
The complete technical report covers the project design, component selection, circuit construction, testing procedures, results, circuit diagram and bill of materials.

[View and Download the Complete Project Report](Documentation/Edwin%20Muoki%2013674%20Deep%2023%20M%20project%20write%20up%20final%20copy.docx)


## Project Photographs

### Complete Water Level Indicator and Automatic Pump Controller

![Completed Prototype](Images/Water%20Level%20Indicator%20and%20Automatic%20Pump%20Contoller%20complete.jpeg)

### Water Level Indicator and Automatic Pump Controller

![Project Setup](Images/Water%20Level%20Indicator%20and%20Automatic%20Pump%20Controller%20.jpeg)

[View Project Photographs](Images/)

---

**Project Category:** Electronics | Automation | Water Management | Control Systems

**Implementation:** Discrete Transistor-Based Electronic Control

**Supply Voltage:** 5V DC
