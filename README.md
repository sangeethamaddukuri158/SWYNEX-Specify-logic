# SWYNEX-Specify-logic
Digital controller  - SWYNEX VLSI Internship Task 1
Task 01: Specify Logic — Simulated Digital Controller
1. Overview & Tools Used
- Project: Simulated Digital Controller (SWYNEX VLSI Design Internship, Curriculum V2 / Task 01).
- Objective: Specify controller logic, write the truth table and document clock/reset assumptions.
- Tools Used: Python 3, pandas and CSV/Markdown editor.
- Environment: Sandbox using synthetic practice data only.
2. Input Files & Field Definitions
- practice-data.csv — Original input, unchanged: 16 records (T01–T16) and 6 fields.
- data-dictionary.csv — Field definitions.
- validation-template.csv — Validation recording format
Field Name	Type / Domain	Description
case_id	String (T01–T16)	Unique test identifier
reset	1-bit Binary (0, 1)	Controller reset signal
enable	1-bit Binary (0, 1)	Controller enable signal
input_a	1-bit Binary (0, 1)	Primary logic data input A
input_b	1-bit Binary (0, 1)	Primary logic data input B
expected_output	1-bit Binary (0, 1)	Expected controller logic output
Note: All sample data is synthetic. Additional edge-case inputs created for validation are also synthetic.
3. Clock, Reset, and Input Assumptions
1. Clock Behavior: The specified Boolean logic is combinational. For a synchronous implementation, inputs may be sampled on the rising clock edge. Clock frequency is not specified.
2. Reset Priority (reset): Active-high (reset = 1). Reset has the highest priority and forces the output to 0, regardless of other inputs.
3. Enable Behavior (enable): Active-high (enable = 1). When reset is inactive and enable is 0, the controller outputs 0. When reset is 0 and enable is 1, the controller performs a two-input AND operation.
4. Input Domain Constraint: All logic inputs must be strictly 1-bit binary (0 or 1). Missing and non-binary values are rejected during validation.
4. Logic Specification & Truth Table
Boolean Equation:
Y = (NOT reset) AND enable AND input_a AND input_b
Compact Truth Table (X = Don't Care)
reset	enable	input_a	input_b	expected_output	Behavior
1	X	X	X	0	Reset Override (T09–T16)
0	0	X	X	0	Disabled (T01–T04)
0	1	0	0	0	Active AND (T05)
0	1	0	1	0	Active AND (T06)
0	1	1	0	0	Active AND (T07)
0	1	1	1	1	Active AND (T08)
The complete 16-row truth table is available in truth_table.csv.
5. Original-to-Output Workflow (Reproducibility Steps)
1. Preserve Originals: Open practice-data.csv and data-dictionary.csv without modifying the original input files.
2. Analyze Input Vectors: Group all 16 rows (T01–T16) by reset and enable states to derive the governing Boolean rule.
3. Document Assumptions: Record clock, reset, enable and binary-domain constraints before running tests.
4. Generate Working Output: Create a separate working file containing calculated output values.
5. Validate Edge Cases: Run normal, missing-input and constraint-violation test cases.
6. Record Results: Compare expected and observed outputs using the validation template structure.
7. Reproduce Results: Execute python3 validate.py.
