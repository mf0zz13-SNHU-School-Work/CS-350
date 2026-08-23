# CS 350 Portfolio: Emerging Systems Architectures and Technologies

This repository contains selected portfolio artifacts from CS 350, focused on embedded systems, hardware interfaces, and software that controls physical components through a Raspberry Pi.

## Portfolio Artifacts

| Artifact | Description | Key Concepts |
| --- | --- | --- |
| `artifacts/Module5-Morse-Code-State-Machine/Milestone3.py` | A Raspberry Pi application that uses a state machine to transmit Morse code messages with red and blue LEDs. A button toggles the active message between `SOS` and `OK`, and a 16x2 LCD displays the message being sent. | GPIO control, state machines, threaded execution, LCD output, event-driven input |
| `artifacts/Module7-Thermostat/Thermostat.py` | A thermostat prototype that reads temperature data from an AHTx0 sensor, controls heat/cool/off states, drives LED indicators, updates an LCD, and sends periodic serial status messages. | I2C sensors, PWM LEDs, serial communication, state machines, embedded UI feedback |

## Project Summary

These projects solve common embedded-systems problems: reading input from hardware, making decisions from that input, and producing meaningful physical output. The Morse code project focuses on translating a message into timed LED signals while responding to a button press. The thermostat project expands that foundation into a more complete embedded application that monitors temperature, tracks a user-selected setpoint, controls visual indicators for heating and cooling states, and reports status over a serial interface.

Together, these artifacts demonstrate how software can manage hardware components through clear control logic. They also show how state-machine design can keep embedded behavior organized when the system has multiple modes, inputs, outputs, and timing requirements.

## Reflection

### What did I do particularly well?

I did particularly well at organizing hardware behavior around explicit states. In both artifacts, the state machine makes the program easier to reason about because each mode has a defined purpose and transition path. I also built user feedback into the projects through LEDs and LCD output, which makes the embedded system easier to test, demonstrate, and troubleshoot.

### Where could I improve?

I could improve these projects by separating hardware configuration from application logic more completely. For example, GPIO pin assignments, timing values, display settings, and sensor setup could be placed in a configuration section or separate module. I would also like to add more defensive handling for hardware initialization failures and create a simulation-friendly version of the code so the logic can be tested without requiring the full Raspberry Pi circuit.

### What tools and resources am I adding to my support network?

I am adding the Raspberry Pi documentation, GPIO Zero documentation, Adafruit CircuitPython libraries, Python state-machine resources, serial communication references, and GitHub version control practices to my support network. These resources are useful because they connect the software design decisions directly to the hardware constraints of embedded development.

### What skills from this project will transfer to other projects or coursework?

The most transferable skills are state-machine design, hardware abstraction, event-driven programming, serial communication, and debugging across software and physical devices. These skills apply well beyond this course because many systems, from IoT devices to robotics and automation platforms, need software that can react reliably to real-world input.

### How did I make this project maintainable, readable, and adaptable?

I made the projects maintainable by using descriptive class and method names, grouping related behavior into classes, and documenting the purpose of the major hardware interactions. The Morse code dictionary makes the message-transmission logic adaptable to additional characters and messages. The thermostat state machine keeps heating, cooling, and off behavior separated, making it easier to extend the project with additional modes, sensors, or output devices in the future.

## Repository Structure

```text
artifacts/
  Module5-Morse-Code-State-Machine/
    Milestone3.py
  Module7-Thermostat/
    Thermostat.py
```
