# Raspberry Pi State Machines — Thermostat and Morse Code

Two Python/Raspberry Pi projects that coordinate physical inputs and outputs through explicit state machines. The artifacts progress from timed Morse-code signaling to a thermostat prototype that reads a sensor, manages heating/cooling modes, updates an LCD, and emits periodic serial diagnostics.

> **Status:** Academic embedded-systems prototypes designed for the course circuit. Both scripts initialize hardware as soon as they start and have not been adapted for hardware-free execution.

## Portfolio artifacts

| Artifact | Behavior | Engineering concepts |
| --- | --- | --- |
| [Morse-code state machine](artifacts/Module5-Morse-Code-State-Machine/Milestone3.py) | Sends `SOS` or `OK` with red and blue LEDs, displays the active message, and changes the message when a button is pressed | Finite-state control, timed output, event-driven input, threading, LCD output |
| [Thermostat](artifacts/Module7-Thermostat/Thermostat.py) | Reads an AHTx0 sensor, cycles through off/heat/cool, adjusts a setpoint, drives PWM LEDs, updates an LCD, and writes status over serial every 30 seconds | Sensor input, feedback states, PWM, I2C, serial communication, concurrent display updates |

## State models

The thermostat uses one button to cycle through its operating modes:

```mermaid
stateDiagram-v2
    [*] --> Off
    Off --> Heat: state button
    Heat --> Cool: state button
    Cool --> Off: state button
```

The Morse-code machine returns to `off` between each timed signal state. The selected message determines the sequence of dots, dashes, character pauses, and word pauses:

```mermaid
stateDiagram-v2
    [*] --> Off
    Off --> Dot
    Dot --> Off
    Off --> Dash
    Dash --> Off
    Off --> DotDashPause
    DotDashPause --> Off
    Off --> LetterPause
    LetterPause --> Off
    Off --> WordPause
    WordPause --> Off
```

## Hardware mapping

Pin numbers below are taken directly from the scripts.

| Component | Connection | Used by |
| --- | --- | --- |
| Red LED | GPIO 18 | Both artifacts |
| Blue LED | GPIO 23 | Both artifacts |
| Message/state button | GPIO 24 | Both artifacts |
| Increase-setpoint button | GPIO 25 | Thermostat |
| Decrease-setpoint button | GPIO 12 | Thermostat |
| Character LCD RS / EN | GPIO 17 / 27 | Both artifacts |
| Character LCD D4 / D5 / D6 / D7 | GPIO 5 / 6 / 13 / 26 | Both artifacts |
| AHTx0 temperature/humidity sensor | Raspberry Pi I2C bus | Thermostat |
| Serial diagnostics | `/dev/ttyS0`, 115200 baud | Thermostat |

The repository does not include a wiring diagram. Confirm voltage, resistors, component pinouts, and a common ground before powering a circuit.

## Software prerequisites

- A Raspberry Pi with Python 3 and enabled GPIO access
- `gpiozero`
- `python-statemachine`
- Adafruit Blinka (`board` and `digitalio`)
- `adafruit-circuitpython-charlcd`
- `adafruit-circuitpython-ahtx0` for the thermostat
- `pyserial` for the thermostat

No dependency lock file or package versions are committed, so install packages in an isolated environment and verify compatibility with the Raspberry Pi OS and Python version in use. Hardware interfaces such as I2C and the serial port must also be enabled at the operating-system level.

## Running on the course circuit

Run each script from its artifact directory:

```bash
cd artifacts/Module5-Morse-Code-State-Machine
python3 Milestone3.py
```

```bash
cd artifacts/Module7-Thermostat
python3 Thermostat.py
```

The scripts access GPIO, LCD, sensor, and—in the thermostat—serial devices during module initialization. They will fail early when the expected devices, permissions, or libraries are unavailable. Stop either program with `Ctrl+C`; the current implementations use a background display thread and perform only limited explicit shutdown coordination.

## Observability and testing scope

The thermostat prints debug information locally and writes a comma-delimited state, temperature, and setpoint message to the configured serial port every 30 seconds. This is useful device-level diagnostic output, not a cloud telemetry or production observability system.

The repository does not contain automated tests or hardware abstractions. Future work should isolate state logic from GPIO access, inject sensor and clock dependencies, handle missing devices, centralize pin/timing configuration, and provide a simulation mode for repeatable unit tests.

## Competencies demonstrated

- Modeling event-driven behavior with finite state machines
- Integrating GPIO, I2C sensors, PWM outputs, character displays, and serial communication
- Coordinating continuous display work with button callbacks
- Translating physical-system requirements into traceable software states
- Reasoning about hardware-dependent failure modes and testability

<details>
<summary>Development reflection</summary>

I was most successful at organizing behavior around named states. Each mode has a defined responsibility and transition path, which makes interactions among buttons, LEDs, displays, and timing easier to reason about.

The most valuable next improvement would be stronger separation between hardware configuration and application logic. Pin assignments, timing values, device setup, and state decisions could be divided into replaceable components so the behavior can be tested without the full circuit.

The transferable skills include state-machine design, event-driven programming, hardware integration, serial diagnostics, and debugging across both software and physical components.

</details>

## Academic context

Created by Michael Foster for CS 350: Emerging Systems Architectures and Technologies at Southern New Hampshire University. The projects build on course-provided scaffolding and earlier module examples; the portfolio work adapts and integrates that material for the assigned circuits.
