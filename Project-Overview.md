# Introduction 

This project, _Garden Party_, is a system to measure and record the various physical parameters used in a small scale greenhouse. It also serves as a platform for demonstrating embedded systems design and programming techniques. 

# Project Overview 
The project is divided into two main phases. Phase one implements the data collection equipment (sensors and data processing). Phase two implements system control elements (water/food tank and flow control devices). Phase one is ongoing, phase two is a future upgrade. 

The system will use a micro-controller device (such as an Arduino) to interface to field sensors (temperature, humidity, water level). The micro-controller will upload the collected data to a more powerful system (a stand-alone computer such as Beaglebone). The more powerful computer will add the data to a database. It will also serve web-based data to users on the local network to give current system status as well as trends. 

# Documentation Overview 
The project uses the Wiki pages to serve as the documentation area. The _Garden Party_ project documentation includes requirements, specifications, implementation, and tests. 

## Requirements 
Requirements are ["statement[s] that identify a necessary attribute, capability, characteristic, or quality of a system for it to have value"](https://en.wikipedia.org/wiki/Requirement). The requirements are expanded in the specification. Testing will confirm the requirements are met. The requirements for _Garden Party_ have a requirement text in brackets and a rationale explaining the significance of the requirement.

## Specifications 
Specifications provide high-level implementation details. The specifications explain how the system meets the requirements. Specifications will included a link to the requirement(s) being fulfilled by the particular specifications.

## Implmentation  
The implementation details for _Garden Party_ include hardware schematics and software code. The hardware documentation will include Bill of Materials (BOM) and wiring details. The software will include microcontroller code. It will include pointers to the Specification, where practicable.

## Testing
Testing will ensure the system meets all the requirements. This will require a test procedure and documenting the test results.  