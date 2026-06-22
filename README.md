FPGA-Based Digital Compensator Design for Buck Converter
Overview
This project presents the complete design, discretization, and FPGA implementation of digital compensators for closed-loop control of a DC-DC buck converter. Both voltage-mode control (Type-III compensator) and current-mode control (Type-II compensator) are implemented and validated using hardware-in-the-loop (HIL) simulation on a Xilinx Artix-7 FPGA.

Table of Contents
Features

Converter Specifications

Control Architecture

Compensator Design

Digital Discretization

FPGA Implementation

Results

Technologies Used

Project Structure

Getting Started

Conclusion

Features
Dual Control Modes: Voltage-mode (Type-III) and current-mode (Type-II) control

Digital Discretization: Tustin (bilinear) transformation for z-domain conversion

FPGA Deployment: Real-time implementation on Xilinx Artix-7 FPGA (Nexys A7 board)

Hardware-in-the-Loop Validation: MATLAB/Simulink FIL simulation

Digital PWM Generation: High-resolution programmable PWM for switching control

Comprehensive Analysis: Bode plots, step responses, and comparative studies

Converter Specifications
Parameter	Value
Input Voltage (
V
i
n
V 
in
​
 )	30 V
Inductance (
L
L)	200 µH
Capacitance (
C
C)	400 µF
ESR (
r
r)	0.1 Ω
Load Resistance (
R
R)	5 Ω
Switching Frequency (
f
s
w
f 
sw
​
 )	100 kHz
Sampling Period (
T
s
T 
s
​
 )	10 µs
Control Architecture
Voltage-Mode Control (Type-III Compensator)
The control-to-output transfer function for the buck converter is:

G
p
(
s
)
=
V
i
n
L
C
⋅
1
+
s
C
r
s
2
+
s
(
r
L
+
1
R
C
)
+
1
L
C
G 
p
​
 (s)= 
LC
V 
in
​
 
​
 ⋅ 
s 
2
 +s( 
L
r
​
 + 
RC
1
​
 )+ 
LC
1
​
 
1+sCr
​
 
Design Specifications:

Crossover Frequency (
f
c
f 
c
​
 ): 5 kHz

Phase Margin: 60°

Type-III Compensator:

G
c
(
s
)
=
K
c
s
⋅
(
1
+
s
ω
z
1
)
2
(
1
+
s
ω
p
1
)
2
G 
c
​
 (s)= 
s
K 
c
​
 
​
 ⋅ 
(1+ 
ω 
p1
​
 
s
​
 ) 
2
 
(1+ 
ω 
z1
​
 
s
​
 ) 
2
 
​
 
Design Parameters:

Parameter	Value
Zero Frequency (
f
z
f 
z
​
 )	1.90 kHz
Pole Frequency (
f
p
f 
p
​
 )	13.14 kHz
Compensator Gain (
K
c
K 
c
​
 )	7364.86
Phase Boost	96.67°
Current-Mode Control (Type-II Compensator)
Simplified plant transfer function:

G
p
(
s
)
=
R
⋅
1
+
s
r
C
1
+
s
R
C
G 
p
​
 (s)=R⋅ 
1+sRC
1+srC
​
 
Design Specifications:

Crossover Frequency (
f
c
f 
c
​
 ): 1 kHz

Phase Margin: 60°

Type-II Compensator:

G
c
(
s
)
=
K
c
s
⋅
1
+
s
ω
z
1
+
s
ω
p
G 
c
​
 (s)= 
s
K 
c
​
 
​
 ⋅ 
1+ 
ω 
p
​
 
s
​
 
1+ 
ω 
z
​
 
s
​
 
​
 
Design Parameters:

Parameter	Value
Zero Frequency (
f
z
f 
z
​
 )	452.12 Hz
Pole Frequency (
f
p
f 
p
​
 )	2.21 kHz
Compensator Gain (
K
c
K 
c
​
 )	6946.19
Phase Boost	41.34°
Digital Discretization
Continuous-time compensators are converted to discrete-time equivalents using the Tustin (Bilinear) Transformation:

s
=
2
T
⋅
1
−
z
−
1
1
+
z
−
1
s= 
T
2
​
 ⋅ 
1+z 
−1
 
1−z 
−1
 
​
 
where 
T
=
10
μ
s
T=10μs is the sampling period. This method preserves frequency response characteristics and is preferred for digital control applications.

Discretized Compensators
Voltage-Mode (Type-III):

G
c
(
z
)
=
0.9882
z
3
−
0.7652
z
2
−
0.9756
z
+
0.7778
z
3
−
1.831
z
2
+
1.004
z
−
0.1728
G 
c
​
 (z)= 
z 
3
 −1.831z 
2
 +1.004z−0.1728
0.9882z 
3
 −0.7652z 
2
 −0.9756z+0.7778
​
 
Current-Mode (Type-II):

G
c
(
z
)
=
0.1611
z
2
+
0.004513
z
−
0.1566
z
2
−
1.87
z
+
0.8701
G 
c
​
 (z)= 
z 
2
 −1.87z+0.8701
0.1611z 
2
 +0.004513z−0.1566
​
 
FPGA Implementation
Hardware Platform
Board: Digilent Nexys A7

FPGA: Xilinx Artix-7 XC7A100T

Key Resources:

15,000+ logic slices

240 DSP slices

32 MB DDR2

1 MSPS dual-channel ADC (XADC)

450 MHz internal clock support

Implementation Workflow
Design: s-domain compensators in MATLAB

Discretization: Tustin transformation

Simulation: z-domain validation in Simulink

Synthesis: VHDL/Verilog generation via HDL Coder

Deployment: Bitstream generation and FPGA programming

Validation: FPGA-in-the-loop (FIL) simulation

Block Diagram
text
Reference Voltage → [Error] → [Digital Compensator] → [Digital PWM] → [Buck Converter] → Output
                        ↑                                      ↓
                   [FPGA Hardware Implementation]    [Switching Signals]
Results
Frequency Domain Analysis
Bode plots confirm:

Desired crossover frequencies achieved

Phase margins meet specifications

Excellent frequency response preservation after discretization

Time Domain Analysis
Output voltage tracking matches reference accurately

Inductor current regulation within limits

FPGA hardware results correlate strongly with simulation

Comparative Analysis
Comparison	Outcome
s-domain vs. z-domain	Excellent agreement
Simulink vs. FPGA HIL	Minor discrepancies within acceptable limits
Voltage-mode vs. Current-mode	Both meet design specifications
Technologies Used
Tool/Language	Purpose
MATLAB	Control system design, Bode analysis
Simulink	System modeling, FIL simulation
Xilinx Vivado	FPGA synthesis, implementation
HDL Coder	Automatic VHDL/Verilog generation
Digilent Nexys A7	Hardware platform
Project Structure
text
├── MATLAB_Scripts/
│   ├── voltage_mode_design.m      # Type-III compensator design
│   └── current_mode_design.m      # Type-II compensator design
├── Simulink_Models/
│   ├── voltage_mode_sdomain.slx   # s-domain model
│   ├── voltage_mode_zdigital.slx  # z-domain model
│   ├── voltage_mode_fil.slx       # FPGA-in-loop model
│   ├── current_mode_sdomain.slx
│   ├── current_mode_zdigital.slx
│   └── current_mode_fil.slx
├── FPGA_Implementation/
│   ├── hdl_code/                  # Generated VHDL/Verilog
│   └── bitstream/                 # FPGA bitstream files
├── Results/
│   ├── bode_plots/                # Frequency response plots
│   └── waveforms/                 # Time-domain simulation results
└── README.md
Getting Started
Prerequisites
MATLAB R2020a or later

Simulink with HDL Coder

Xilinx Vivado 2019.1 or later

Digilent Nexys A7 board (or compatible Artix-7 board)
