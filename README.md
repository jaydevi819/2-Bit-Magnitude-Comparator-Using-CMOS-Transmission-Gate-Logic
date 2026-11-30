# 2-Bit Magnitude Comparator | CMOS Transmission Gate Logic

A transistor-level implementation of a 2-bit magnitude comparator, developed from independently derived Boolean functions and implemented using CMOS Transmission Gate logic.

## The Design

The objective was to realise three comparison functions:

- G: A > B
- E: A = B
- L: A < B

Rather than adopting a predefined circuit, I developed the Boolean expressions and worked towards their transistor-level realisation.

## Design Development

**01. Boolean Derivation**

Derived the three comparison functions independently, using the MSB-first comparison principle and XNOR-based expressions.

**02. Gate-Level Architecture**

Translated the simplified Boolean functions into their corresponding gate-level circuits.

**03. Transistor-Level Design**

Developed individual Transmission Gate-based implementations for the greater-than, equality and less-than functions.

**04. Physical Layout**

Created the corresponding CMOS layouts in Microwind.

**05. Simulation and Analysis**

Verified all 16 input combinations and investigated the electrical characteristics of the implemented circuits.

## Simulation Results

| Parameter | G | E | L |
|---|---:|---:|---:|
| Rise time | 6 ps | 7 ps | 6 ps |
| Fall time | 6 ps | 7 ps | 6 ps |
| Propagation delay | 0.083 ns | 0.21 ns | 0.05 ns |

Additional observations:
- Logic-high voltage: approximately 1.04 V.
- Logic-low voltage: close to 0 V.
- Output resistance estimates: G = 40 kΩ, E = 200 kΩ, L = 14.28 kΩ.

*Results obtained through Microwind simulation under the project's simulation conditions.*

## What This Project Represents

For me, the important part was not just implementing a comparator, but understanding the connection between Boolean expressions, transistor arrangements and the resulting electrical behaviour.

Every stage, from the initial Boolean derivation to the final layout and simulation, was independently developed.

## Tools

Microwind | CMOS | Transmission Gate Logic | Boolean Algebra | VLSI Design

## Author

**Jaydeviba Jadeja**  
Electronics & Communication Engineering  
Nirma University

