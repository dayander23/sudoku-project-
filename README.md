# sudoku-project-
sudoku puzzle solver

This project solves Sudoku puzzles using Constraint Satisfaction Problem (CSP) techniques in Python.

It includes two solvers:
- A Basic Backtracking Solver
- A Smart Backtracking Solver that uses MRV (Minimum Remaining Values) and Forward Checking (FC) for better performance.

---

## Project Tasks

### Task 1 – CSP Formulation
- **Variables:** Each Sudoku cell (row, column)
- **Domains:** Possible numbers {1–9}
- **Constraints:**
  - Each row must contain unique numbers.
  - Each column must contain unique numbers.
  - Each 3×3 subgrid must contain unique numbers.

---

### Task 2 – Basic Backtracking
- Fills empty cells by trying numbers 1–9 in order.
- Checks constraints before placing each value.
- Stops when all cells are filled correctly.

---

### Task 3 – Smart Backtracking
- Uses MRV to pick the cell with the fewest legal values.
- Uses Forward Checking to eliminate impossible values early.
- Results in fewer recursive calls and faster solving times.

---

### Task 4 – Analysis
The program reports:
- Solving time for each puzzle.
- Number of value assignment attempts.
- Comparison between both solvers.

---

## Puzzles Included
Four difficulty levels:
1. Easy  
2. Medium  
3. Hard  
4. Evil

---

## How to Run

1. Open a terminal or VS Code.
2. Run the solver with:
   ```bash
   python sudoku_csp_solver.py
