Task 02 – Write Verilog

1. Project Overview
   This project implements a simple digital controller using Verilog HDL.

2. Tools Used
   - EDA Playground
   - Icarus Verilog Simulator
   - Notepad
   - Excel

3. Input Fields
   - reset
   - enable
   - input_a
   - input_b
     Output:- Y

4. Logic Implemented
   Y = (~reset) & enable & input_a & input_b
   The output becomes HIGH only when reset is LOW and all other inputs are HIGH.

5. Validation
   A total of 18 simulation tests were performed:
   - 16 original practice-data test cases.
   - 1 missing/unknown-input test.
   - 1 unconnected-input test.
   All 16 original tests passed. The two additional tests produced the expected unknown output (x).

6. Assumptions
   All normal inputs are binary values (0 or 1).
   - Reset is active HIGH.
   - Unknown and high-impedance values are used only for simulation testing.

7. Limitations
   - This is a simulated practice project.
   - No physical hardware implementation was performed.
   - Unknown and high-impedance input behavior was tested in simulation only.