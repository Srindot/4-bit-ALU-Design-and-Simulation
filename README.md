4-bit ALU Design and Simulation
This project presents the design and implementation of a 4-bit Arithmetic Logic Unit (ALU) using a comprehensive digital design workflow.

Layouts:
**NOT gate**:
![alt text](image.png)

![alt text](image-1.png)

![alt text](image-2.png)

![alt text](image-3.png)

Features
The ALU accepts two 4-bit inputs (A and B) and two select lines (s 
1
​
 , s 
0
​
 ) to perform one of four operations. The functionality is selected as follows:

Addition: (s 
1
​
 =0, s 
0
​
 =0)

Subtraction: (s 
1
​
 =0, s 
0
​
 =1) - Achieved using 2's complement arithmetic.

Comparison: (s 
1
​
 =1, s 
0
​
 =0) - Outputs signals for A>B, A<B, or A=B.

Bitwise AND: (s 
1
​
 =1, s 
0
​
 =1)

Implementation Details
The ALU's architecture is composed of several key modules:

Adder: A 4-bit adder is constructed from a cascade of full adder circuits.

Subtractor: The subtractor is implemented using the adder with a control input to perform 2's complement subtraction.

Comparator: This module takes the 4-bit inputs and outputs three separate signals to indicate the result of the comparison.

ANDing Logic: A simple module that performs a bitwise AND operation on the two 4-bit inputs.

Decoder: A decoder block uses the two select lines to enable the appropriate ALU operation.

Enable Block: This block controls the flow of data, enabling the ALU inputs and outputs based on a control signal.

The entire design process was executed using a standard VLSI toolchain:

Logical Design: The functionality of each module was described and verified using the hardware description language Verilog.

Circuit Simulation: Transistor-level circuit analysis and simulation were performed using Ngspice, based on a TSMC 180nm technology model.

Physical Layout: The final physical design and layout of the circuit were created with the open-source software Magic, utilizing SCMOS technology.

Performance Analysis
After generating the physical layout, propagation delays (tpd) were calculated for key components to analyze performance:

Adder: Typical propagation delay values were measured around 6.8×10 
−8
  seconds.

Subtractor: Typical propagation delay values were measured around 1.0×10 
−7
  seconds.

ANDing Logic: Typical propagation delay values were measured around 2.6×10 
−8
  seconds.

Comparator: Propagation delays for the comparison outputs were measured, with values typically ranging from 5.8×10 
−8
  to 9.2×10 
−8
  seconds.

This project successfully demonstrates the full VLSI design flow from conceptual design and logical description to a final, verified layout and performance analysis.