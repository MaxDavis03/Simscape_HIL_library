# Simscape_HIL_library
Library of sensor and actuator interfaces for use in MATLAB simulink/simscape designs. Rapidly prototype or move to production with prebuilt subsystems to interface with input devices such as game controllers and vr headsets, electronics such as sensors and actuators, and general gpio applications.

# Simscape_HIL_library

Library of sensor and actuator interfaces for use in MATLAB Simulink/Simscape designs. Rapidly prototype or move to production with prebuilt subsystems to interface with input devices such as game controllers and VR headsets, electronics such as sensors and actuators, and general GPIO applications.

**Version:** 1.0  
**Date:** 19 April 2026  
**MATLAB Version:** R2025b  

---

## Overview

This library provides ready-to-use Simulink subsystems for hardware-in-the-loop (HIL) testing and rapid prototyping. Each subsystem is fully documented, includes decoded outputs in engineering units, and is designed to work with MATLAB Simulink in **Connected IO mode** (Monitor & Tune / Run on Hardware).

All subsystems have been tested on the hardware listed below. Setup instructions are included for each board and device.

---

## Contributing

Subsystems are organized by category. To add a new device:
1. Create a folder under the appropriate category (`Sensors/`, `InputDevices-and-HMI/`, etc.)
2. Include the `.slx` file, a `setup-instructions.md`, and any relevant datasheets

---

## License

See [LICENSE](LICENSE) for terms.