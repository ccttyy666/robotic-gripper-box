# Gripper Box — Mechanical CAD Design

**Author:** Tingyu Chen  
**Date:** November 29, 2026

## Overview

This repository contains the mechanical CAD files for a robotic gripper box. The design is provided as individual SOLIDWORKS part files (`.SLDPRT`) and a complete assembly file (`.SLDASM`).

The filenames indicate a design incorporating an MG90S servo envelope, a steering wheel, an eccentric horn socket, a guide rail, a slider mechanism, a housing, and a robot-to-gripper connector.

## File Structure

```text
tingyu_gripper_box/
├── 01_ECCENTRIC_HORN_SOCKET_SHORT_SKIRT_D3.SLDPRT
├── 04_LEFT_INTEGRAL_C_RAIL.SLDPRT
├── base_lower.SLDPRT
├── base_upper.SLDPRT
├── driver_box.SLDPRT
├── frank_to_gripper_connector.SLDPRT
├── MG90S_APPROX_ENVELOPE.SLDPRT
├── slider.SLDPRT
├── slider_upper.SLDPRT
├── Steering_wheel.SLDPRT
└── whole_gripper_assembly.SLDASM
```

## Components

| CAD file | Intended component (based on filename) |
| --- | --- |
| `01_ECCENTRIC_HORN_SOCKET_SHORT_SKIRT_D3.SLDPRT` | Eccentric horn socket |
| `04_LEFT_INTEGRAL_C_RAIL.SLDPRT` | Left integral C-shaped guide rail |
| `base_lower.SLDPRT` | Lower base |
| `base_upper.SLDPRT` | Upper base |
| `driver_box.SLDPRT` | Driver housing |
| `frank_to_gripper_connector.SLDPRT` | Robot-to-gripper connector |
| `MG90S_APPROX_ENVELOPE.SLDPRT` | Approximate MG90S servo envelope model |
| `slider.SLDPRT` | Slider |
| `slider_upper.SLDPRT` | Upper slider component |
| `Steering_wheel.SLDPRT` | Steering wheel component |
| `whole_gripper_assembly.SLDASM` | Complete gripper assembly |

## Requirements

- SOLIDWORKS 2020 (the author's software version). Compatibility with the supplied CAD files should be verified before use.
- All referenced part files must be accessible when opening the assembly.

## Getting Started

1. Download and extract the archive.
2. Keep the assembly and all part files in the same directory.
3. Open `whole_gripper_assembly.SLDASM` in SOLIDWORKS.
4. Resolve any missing component references if prompted.
5. Inspect the assembly, component geometry, mates, clearances, and motion before fabrication.
6. If needed, export individual parts to STEP for CAD exchange or STL for 3D printing.

## Design and Fabrication Notes

- The MG90S envelope is identified as approximate and should not be treated as a verified dimensional model.
- Confirm servo dimensions, mounting interfaces, tolerances, material selection, and mechanical clearances before manufacturing.
- Verify the robot mounting interface and the gripper's range of motion before installation.
- No manufacturing drawings, electrical wiring diagrams, firmware, or control software are included in the supplied archive.

## Project Status

The supplied files constitute a mechanical CAD design. Assembly operation, load capacity, gripping force, manufacturing parameters, and hardware compatibility have not been verified from the archive.
