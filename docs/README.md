# SWYNEX VLSI DESIGN INTERNSHIP
## Task 01 - Specify Logic

### 1. Objective
Specify the logic of a fictional digital controller using the supplied
practice dataset. Generate a truth table and validate the specification.

### 2. Tools
- Ubuntu on Windows Subsystem for Linux (WSL)
- Python 3
- Git
- CSV files for input and output
- Markdown for documentation

### 3. Input files
The original files are preserved in the input directory:
- practice-data.csv
- data-dictionary.csv
- validation-template.csv

The dataset contains 16 records and six fields:
case_id, reset, enable, input_a, input_b, expected_output.

### 4. Boolean logic
The derived Boolean expression is:

Y = NOT(R) AND E AND A AND B

Y = R' E A B

The output is HIGH only when reset=0, enable=1,
input_a=1 and input_b=1.

### 5. Truth table
The complete 16-combination truth table is available at:
output/truth-table.csv

### 6. Clock and reset assumptions
- The specified function is combinational.
- Reset is active-high.
- Reset inhibits the output when reset=1.
- Reset has logical priority over enable and data inputs.
- No clock input or sequential state is present in the supplied dataset.
- No clock edge behavior or synchronous/asynchronous reset timing
  is inferred from the supplied data.
- The output is evaluated directly from the current input values.

### 7. Validation
Three validation scenarios are recorded:
1. Normal valid input: output is 1.
2. Missing input_a: input is rejected.
3. Constraint violation input_a=2: input is rejected.

Expected and observed results are recorded in:
- output/validation-results.csv
- output/completed-validation-template.csv
- evidence/validation-log.txt

All three tests must pass for successful execution.

### 8. Reproduction
From the project root, execute:

    python3 specify_logic.py

The script checks all 16 original records, generates the truth table,
runs validation and creates the evidence log.

### 9. Limitations
- This is a simulated logic specification exercise.
- No RTL, synthesis, timing analysis or physical design is required
  by the supplied Task 01 brief.
- Clock behavior is not specified by the input dataset.
- Missing and non-binary values are rejected rather than silently
  replaced with default values.
- The dataset is fictional practice data.

### 10. Conclusion
The derived logic matches all 16 supplied expected outputs.
The complete truth table and three validation cases are generated.
