Welcome to the perocan wiki!  
perocan = Peripherals Over CAN  

perocan is designed to provide a simple extension for peripheral I/O using the CAN bus on FRC robots. While the FRC RoboRIO provides many I/O interfaces there are disadvantages to using the onboard I/O:
- Routing wires and connecting I/O devices can be difficult to manage, especially when space is limited and/or the RoboRIO is not easily accessible.
- Peripherals that require data processing or use external libraries can consume too much time. The RoboRIO is a real-time control system. Programming in a real-time environment can be challenging for new engineers.
- Hands-on experience, practice and learning requires access to a RoboRIO which are often few and not easily accessible

perocan uses the 72 MHz 32-bit Cortex-M4 processor in the Teensy v3.2. It is programmed just like an Arduino. The Teensy is akin to a supersized Arduino, which is an 8-bit microcontroller. The Teensy offers a built-in CAN interface which Arduino does not. This allows the Teensy to be easily interfaced to the RoboRIO via CAN.

The perocan library in this repository is intended to be used from the RoboRIO, the perocan device itself, as well as any arduino device (using an external CAN interface).

| [Documentation](https://github.com/daveml/perocan/wiki/Documentation)      | ![](https://github.com/daveml/perocan/blob/master/images/perocan_v0.3.png) |
| ----------- | ----------- |

