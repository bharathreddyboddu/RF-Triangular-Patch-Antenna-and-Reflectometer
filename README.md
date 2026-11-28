# RF Triangular Patch Antenna Design and Microwave Reflectometer

**An RF Engineering Project | Ansys HFSS | Microwave Measurements | WLAN 2.4 GHz**

## Overview

This repository presents two RF engineering studies involving antenna design, electromagnetic simulation and microwave experimentation.

The project consists of:

1. **Triangular Microstrip Patch Antenna Design:** Design and simulation of single-element and dual-element equilateral triangular microstrip patch antennas for 2.4 GHz WLAN applications using Ansys HFSS.
2. **Microwave Reflectometer Experiment:** Experimental investigation of reflected microwave power using an X-band microwave reflectometer setup with a pyramidal horn antenna and a metallic reflecting target.

The project combines electromagnetic simulation with practical microwave laboratory measurements to explore antenna characteristics and RF system behavior.

---

## 1. Triangular Microstrip Patch Antenna Design

### Objective

To design and investigate single-element and dual-element equilateral triangular microstrip patch antennas for WLAN applications around 2.4 GHz using Ansys HFSS.

### Design Specifications

| Parameter | Specification |
|---|---|
| Antenna geometry | Equilateral triangular patch |
| Operating band | 2.4 GHz WLAN |
| Design centre frequency | 2.44 GHz |
| Substrate material | FR4 |
| Relative permittivity | 4.4 |
| Substrate thickness | 1.6 mm |
| Feeding technique | Proximity-coupled feed |
| Configuration | Single-element and dual-element |
| Simulation software | Ansys HFSS |

### Antenna Configurations

**Single-Element Antenna**
- Equilateral triangular microstrip patch.
- Proximity-coupled feeding arrangement.
- Electromagnetic analysis using Ansys HFSS.

**Dual-Element Antenna**
- Two triangular patch elements.
- T-junction power divider feeding arrangement.
- 70.7 Ω quarter-wave transformer section.
- Electromagnetic analysis and comparison with the single-element configuration.

### Simulation Results

| Performance Parameter | Single Element | Dual Element |
|---|---:|---:|
| Resonant frequency | 2.453 GHz | 2.413 GHz |
| Return loss | -12.989 dB | -4.538 dB |
| VSWR | 1.5817 | 3.9549 |
| Maximum gain | 4.31 dB | 3.74 dB |
| -10 dB bandwidth | 50.3 MHz | Not achieved |
| HPBW | Approximately 98° | 56.86° |

### Results and Analysis

**Single-element configuration:**
- Resonates at 2.453 GHz, within the 2.4 GHz WLAN band.
- Achieves a return loss of -12.989 dB.
- Maintains a VSWR of 1.5817.
- Provides a -10 dB impedance bandwidth of 50.3 MHz.
- Achieves a maximum gain of 4.31 dB.

**Dual-element configuration:**
- Resonates at 2.413 GHz.
- Achieves a maximum gain of 3.74 dB.
- Produces a narrower HPBW of 56.86° in the plane of the array.
- Exhibits a return loss of -4.538 dB and a VSWR of 3.9549.
- Does not achieve the -10 dB impedance bandwidth criterion.

The comparison demonstrates that adding a second antenna element does not automatically improve overall antenna performance. Impedance matching and feed-network optimization remain important design considerations.

### Simulation Analysis

The following characteristics were investigated using Ansys HFSS:

- S-parameter (S11) response.
- VSWR versus frequency.
- 2D radiation patterns.
- 3D gain characteristics.
- Electric-field distribution.
- Antenna geometry and feeding configurations.

---

## 2. X-Band Microwave Reflectometer

### Objective

To experimentally investigate reflected microwave power using the reflectometer principle and study how the received detector voltage changes with the distance of a metallic reflecting target.

### Experimental Equipment

1. Klystron power supply.
2. Klystron tube with mount.
3. Isolator.
4. Cooling fan.
5. Frequency meter.
6. Directional coupler.
7. Pyramidal horn antenna.
8. Microwave detector.
9. Cathode Ray Oscilloscope (CRO).
10. Metallic reflecting target.

### Experimental Specifications

| Parameter | Value |
|---|---:|
| Operating frequency | 10.25 GHz |
| Beam voltage | 288 V |
| Repeller voltage | -191 V |
| Beam current | 21 mA |
| Horn dimension | 10.2 cm |
| Calculated wavelength | 2.93 cm |
| Far-field distance | 71.1 cm |
| Reference detector voltage | 1.0 mV |

### Working Principle

The klystron generates an X-band microwave signal that passes through the isolator, frequency meter and directional coupler before reaching the pyramidal horn antenna.

When a metallic sheet is placed in front of the horn antenna, the incident microwave signal is reflected. The reflected signal travels back through the horn and is sampled by the directional coupler.

The microwave detector converts the received reflected power into a voltage, which is observed using a CRO.

The experiment investigates the relationship between target distance and the received detector voltage.

### Experimental Observations

The detector voltage was recorded at different distances between the horn antenna and the metallic target.

| Target Distance | Detector Voltage |
|---|---:|
| Without target | 1.00 mV |
| 75 cm | 11.85 mV |
| 80 cm | 11.11 mV |
| 85 cm | 10.46 mV |
| 90 cm | 9.88 mV |
| 95 cm | 9.36 mV |
| 100 cm | 8.89 mV |

### Results and Analysis

- The detector voltage increases significantly when a metallic reflecting target is introduced.
- The received detector voltage decreases as the target distance increases from 75 cm to 100 cm.
- The measurements demonstrate the detection of reflected microwave signals.
- The experiment illustrates the relationship between target distance and received microwave signal strength.

The calculated antenna gain using the experiment's stated Friis-based method is approximately 6.3 dB.

---

## 3. Tools and Technologies

| Tool / Equipment | Application |
|---|---|
| Ansys HFSS | Electromagnetic antenna modelling and simulation |
| X-band Klystron setup | Microwave signal generation |
| Directional coupler | Separation and sampling of microwave signals |
| Pyramidal horn antenna | Microwave transmission and reception |
| Microwave detector | Reflected signal detection |
| CRO | Detector voltage observation |

---

## 4. Repository Structure

```text
RF-Triangular-Patch-Antenna-and-Reflectometer/
│
├── Antenna Design/
│   │
│   ├── HFSS Files/
│   │   ├── single_triangle.aedt
│   │   └── dual_triangle.aedt
│   │
│   └── Results/
│       ├── Single-element antenna results
│       └── Dual-element antenna results
│
├── Documentation/
│   └── Report.pdf
│
├── Microwave Reflectometer/
│   ├── Microwave Reflectometer Block Diagram.png
│   ├── Reflectometer Test Setup Diagram.png
│   ├── Setup near.png
│   ├── Setup Midrange.png
│   └── Setup Far.png
│
└── README.md
```

---

## 5. Key Learning Outcomes

- Understanding equilateral triangular microstrip patch antenna design.
- Applying electromagnetic design equations to antenna geometries.
- Working with proximity-coupled feeding techniques.
- Understanding T-junction power dividers and impedance matching.
- Analysing S-parameters, return loss and VSWR.
- Interpreting antenna gain and radiation patterns.
- Understanding microwave reflection and directional couplers.
- Performing practical X-band microwave measurements.
- Comparing theoretical concepts with simulation and experimental observations.

---

## 6. Project Documentation

The complete project report, including design equations, antenna configurations, HFSS simulation results, microwave reflectometer theory, experimental procedure, observation tables and calculations, is available in the `Documentation` directory.

The original Ansys HFSS project files are available in `Antenna Design/HFSS Files`.

---

## Conclusion

This project provides practical exposure to RF and microwave engineering through electromagnetic simulation and laboratory experimentation.

The triangular patch antenna study investigates the performance of single-element and dual-element configurations, highlighting the importance of impedance matching, feeding arrangements and radiation characteristics.

The microwave reflectometer experiment demonstrates reflected microwave power measurement and the effect of target distance on the received detector voltage.

Together, these studies strengthen the understanding of antenna design, RF measurements, microwave systems and electromagnetic simulation.

---

**Domain:** Electronics and Communication Engineering | RF and Microwave Engineering

**Software:** Ansys HFSS

**Application Area:** WLAN Antennas and Microwave Measurement Systems
