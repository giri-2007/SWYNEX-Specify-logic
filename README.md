# SWYNEX-Specify-logic
Task 1: Specify Logic — Simulated Digital Controller


1. Overview

This project defines and validates the behavioral logic specification for a 4-input synchronous digital controller (reset, enable, input_a, input_b) using Python in Google Colab.

2. Clock & Reset Assumptions

• Clocking: Synchronous design operating on the positive edge of the system clock (posedge clk).
• Reset (reset): Active-high synchronous reset (reset = 1). When reset = 1, output is immediately forced to 0, overriding enable, input_a, and input_b (cases T09–T16).
• Enable (enable): Active-high enable (enable = 1). When reset = 0 and enable = 0, the controller is disabled and output remains 0 (cases T01–T04).
• Logic Operation: When reset = 0 and enable = 1, the controller performs a 2-input bitwise AND operation (output = input_a AND input_b), producing 1 only when both input_a = 1 and input_b = 1 (case T08).

3. Input Constraints & Edge-Case Handling

• Valid Domain: All four input signals must be strictly binary integers (0 or 1).
• Missing Data Policy: Missing or NaN values are not silently replaced; they are explicitly flagged as ERR_MISSING_INPUT.
• Constraint Violation Policy: Out-of-range or non-binary values (e.g., 2, -1) are rejected and flagged as ERR_CONSTRAINT_VIOLATION.

 ## 4. Condensed Truth Table

| reset | enable | input_a | input_b | expected_output | Controller State |
| --- | --- | --- | --- | --- | --- |
| 1 | X | X | X | 0 | Reset Active (T09-T16) |
| 0 | 0 | X | X | 0 | Controller Disabled (T01-T04) |
| 0 | 1 | 0 | 0 | 0 | Active AND: 0 & 0 = 0 (T05) |
| 0 | 1 | 0 | 1 | 0 | Active AND: 0 & 1 = 0 (T06) |
| 0 | 1 | 1 | 0 | 0 | Active AND: 1 & 0 = 0 (T07) |
| 0 | 1 | 1 | 1 | 1 | Active AND: 1 & 1 = 1 (T08) |




5. Limitations

• Models single-cycle functional behavior without gate-level propagation delays or setup/hold timing analysis.
• Operates on static tabular vectors rather than continuous time-stepped waveforms.

6. Repository Files

• practice-data.csv: Original 16-row input dataset.
• truth_table_output.csv: Full 16-row truth table verification output.
• completed_validation.csv: Validation results for normal, missing-input, and constraint-violation cases.
• vlsiinternship.ipynb: Google Colab notebook containing the Python implementation.
