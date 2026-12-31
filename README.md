# CSI6727 · Applied Quantum Computing: Near-Term Algorithms and Practical Skills

Yonsei University, College of AI Convergence, Department of Computer Science
Intensive graduate course, 4–19 January 2027 · Room A542
Instructor: Dr. Ritajit Majumdar (IBM Quantum) · Teaching assistant: Inho Lee

**Course website:** https://ritajitmajumdar1.github.io/csi6727-applied-qc/

## Before the course
1. Install the environment:
   ```bash
   cd setup
   conda env create -f environment.yml
   conda activate csi6727
   jupyter lab
   ```
   **Prefer not to install locally, or on Windows?** Use [qBraid](https://qbraid.com) and install `setup/requirements.txt` there. (`pyscf` and `ffsim`, used on Days 4 and 7, do not install on native Windows; WSL2 also works.)
2. Run **`setup/00_setup_check.ipynb`**. It should end with **READY FOR DAY 1**.

## How the notebooks work
- Cells marked `# TODO` are for you to complete: replace each `...`.
- A **check cell** after most TODOs prints ✅ or ❌.
- **✍️ Your answer** cells are for short written answers.
- Solutions are released after each session.

## Grading
Assignments 40% · Capstone project 50% · Presentation 10%
