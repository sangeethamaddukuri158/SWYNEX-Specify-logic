
# SWYNEX-Specify-logic

Digital Controller – SWYNEX VLSI Internship Task 1

# Task 01: Specify Logic — Simulated Digital Controller

## 1. Overview & Tools Used

- **Project:** Simulated Digital Controller (SWYNEX VLSI Design Internship, Curriculum V2 / Task 01).
- **Objective:** Specify controller logic, write the truth table and document clock/reset assumptions.
- **Tools Used:** Verilog HDL, Python 3, pandas and CSV/Markdown editor.
- **Environment:** Sandbox using synthetic practice data only.

## 2. Input Files & Field Definitions

- `practice-data.csv` — Original input, unchanged: 16 records (T01–T16) and 6 fields.
- `data-dictionary.csv` — Field definitions.
- `validation-template.csv` — Validation recording format.

| Field Name | Type / Domain | Description |
|---|---|---|
| `case_id` | String (T01–T16) | Unique identifier for each test vector |
| `reset` | 1-bit Binary (0, 1) | Controller reset signal |
| `enable` | 1-bit Binary (0, 1) | Controller enable signal |
| `input_a` | 1-bit Binary (0, 1) | Primary logic data input A |
| `input_b` | 1-bit Binary (0, 1) | Primary logic data input B |
| `expected_output` | 1-bit Binary (0, 1) | Expected controller logic output |

**Note:** All sample data is synthetic.

## 3. Clock, Reset and Input Assumptions

1. **Clock Behavior:** Combinational logic; no clock required. Rising-edge sampling may be assumed in a synchronous system.
2. **Reset Priority:** Active-high reset. When `reset = 1`, output is forced to `0`.
3. **Enable Behavior:** Active-high enable. When `enable = 0`, output is `0`.
4. **Input Constraints:** All inputs must be binary (`0` or `1`).

## 4. Logic Specification & Truth Table

**Boolean Equation:**

```text
Y = (NOT reset) AND enable AND input_a AND input_b
```

### Compact Truth Table (X = Don't Care)

| reset | enable | input_a | input_b | expected_output | Behavior |
|---|---|---|---|---|---|
| 1 | X | X | X | 0 | Reset Override (T09–T16) |
| 0 | 0 | X | X | 0 | Disabled (T01–T04) |
| 0 | 1 | 0 | 0 | 0 | Active AND (T05) |
| 0 | 1 | 0 | 1 | 0 | Active AND (T06) |
| 0 | 1 | 1 | 0 | 0 | Active AND (T07) |
| 0 | 1 | 1 | 1 | 1 | Active AND (T08) | 
## 5. Original-to-Output Workflow (Reproducibility Steps)

1. **Preserve Originals:** Keep the original CSV files unchanged.
2. **Analyze Input Vectors:** Review all 16 rows (T01–T16).
3. **Document Assumptions:** Record clock, reset and enable behavior.
4. **Design Logic:** Derive the Boolean equation.
5. **Write Verilog Code:** Implement the controller module.
6. **Write Testbench:** Verify all 16 input combinations.
7. **Run Simulation:** Compile and execute using a Verilog simulator.
8. **Verify Output:** Compare expected and observed outputs.

## 6. Expected Validation Summary

| Test | Description | Expected Result |
|---|---|---|
| T01 | Normal input | PASS |
| T02 | Reset override | PASS |
| T03 | Enable disabled | PASS |
| T04 | All 16 combinations | 16/16 PASS |

**Expected Result:** All 16 test cases pass if simulation matches the specified logic.

## 7. Conclusion

The simulated digital controller was specified using the supplied synthetic practice data. The controller uses active-high reset priority, active-high enable and a two-input AND operation. The Verilog design and testbench cover all 16 binary input combinations.

**Status:** Logic specification and Verilog code prepared; simulation results require execution.
