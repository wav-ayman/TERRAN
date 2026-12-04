# Mechanical Dimensions & Specifications

## 1. General Configuration

This document records the dimensional specifications of TERRAN's mechanical platform, covering the assembled rover, structural frame components, motor assemblies and wheel configuration.

The platform uses the Wide Revision of the Off-Road Robotics Platform as its mechanical frame basis. The original STL models are retained without modification.

All dimensions are expressed in millimetres (mm), unless otherwise stated.

| Parameter | Specification |
|---|---|
| Platform | TERRAN |
| Frame Configuration | Wide Revision |
| Measurement Unit | Millimetres (mm) |
| Mechanical Frame Source | Off-Road Robotics Platform (Rovers) |

## 2. Overall Rover Dimensions

The following measurements were taken from the assembled TERRAN platform.

| Parameter | Measurement |
|---|---:|
| Overall Length | 214 mm |
| Overall Width | 220 mm |
| Overall Height | 236 mm |
| Wheelbase | 149 mm |
| Ground Clearance | 53 mm |

### Measurement References

- **Overall Length:** Distance between the frontmost and rearmost points of the assembled rover, including the wheels.
- **Overall Width:** Distance between the outermost points on either side of the rover, including the wheels.
- **Overall Height:** Vertical distance from the ground to the highest point of the assembled rover, including the antenna.
- **Wheelbase:** Horizontal centre-to-centre distance between the frontmost and rearmost wheel axles on the same side.
- **Ground Clearance:** Vertical distance between the ground and the lowest point beneath the rover.

These measurements describe the assembled physical platform rather than the dimensions of individual frame components.

## 3. Frame Component Specifications

The following specifications correspond to the selected Wide Revision of the original mechanical platform design.

| Component | Quantity | Length (mm) | Width (mm) | Height / Thickness (mm) |
|---|---:|---:|---:|---:|
| Main Frame V4 | 2 | 180 | 71 | 25 |
| Rockers V2.3 | 2 | 179.3 | 73.7 | 18 |
| Mid Frame-wide | 1 | 150 | 104 | 3.2 |
| Belly Frame-wide | 1 | 160 | 104 | 3.2 |
| Brace Frame-wide | 2 | 110 | 54 | 5 (approx.) |
| Climber Wheel V4 | 4 | Ø50 | — | 7.5 |

*Note: Component dimensions follow the recorded specifications of the selected design. The orientation of individual dimensions follows the original component references. Brace Frame dimensions are approximate.*

### Frame Configuration

The selected configuration uses a nominal width of 104 mm for both the mid frame and belly frame.

The structural assembly incorporates two main frame components, two rocker components and two brace components.

## 4. Motor and Wheel Assembly

TERRAN uses four dual-output-shaft metal gear motors. Each motor provides two opposing output shafts, accommodating a primary rubber drive wheel and a secondary climbing wheel.

The primary drive wheels are 65 mm rubber wheels. They provide the main ground-contact interface and propulsion for the rover.

The opposite motor output shafts carry 50 mm Climber Wheel V4 components. These wheels are positioned above the normal ground-contact level and serve as secondary mechanical support during off-road traversal and obstacle climbing.

### Motor and Wheel Specifications

| Component | Quantity | Specification | Function |
|---|---:|---|---|
| Metal Gear Motor | 4 | Dual-output-shaft | Mechanical drive |
| Rubber Drive Wheel | 4 | 65 mm diameter | Primary propulsion |
| Climber Wheel V4 | 4 | 50 mm diameter × 7.5 mm thick | Secondary climbing support |

### Wheel Arrangement

Each motor carries:
- One 65 mm rubber drive wheel on the primary output shaft.
- One 50 mm Climber Wheel V4 on the opposite output shaft.

The complete assembly therefore incorporates eight wheels across four motor units, with separate primary propulsion and secondary climbing-support functions.

## 5. Dimensional and Configuration Notes

1. Overall dimensions represent measurements taken from the assembled physical rover.
2. The overall height includes the antenna.
3. Overall length and width include the installed wheels.
4. The 149 mm wheelbase is measured between the frontmost and rearmost wheel axle centres on the same side.
5. The 65 mm rubber wheels provide primary propulsion.
6. The elevated 50 mm Climber Wheel V4 components provide additional support during off-road climbing.
7. Frame component specifications originate from the selected Wide Revision design and are distinguished from TERRAN's physical measurements.
8. The downloaded frame STL files remain unchanged.

## 6. Source and Design Attribution

The mechanical frame geometry and associated component specifications are based on the following third-party design:

**Original Design:** Off-Road Robotics Platform (Rovers)  
**Designer:** Froy192_244831  
**Platform:** Printables  
**Source:** https://www.printables.com/model/164264-off-road-robotics-platform-rovers  
**License:** Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)

The original STL files are included in the repository in their unmodified form. The attribution and licensing details are documented separately in `Credits.md`.

---

**Document:** Mechanical Dimensions & Specifications  
**Project:** TERRAN  
**Section:** Hardware / Mechanical Design  
**Units:** Millimetres (mm)
