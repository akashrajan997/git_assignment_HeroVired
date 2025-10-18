# CalculatorPlus & Geometry Calculator Assignment

## Repository Name: `git_assignment_HeroVired`

This repository contains Python applications for the HeroVired Git Assignment:

1. **CalculatorPlus** – Basic arithmetic operations with square root support and divide-by-zero fix.  
2. **Git LFS Example** – Handling large files efficiently with Git LFS.  
3. **Geometry Calculator** – Calculating areas of circle and rectangle using Git stash workflow.

---

## Q1: CalculatorPlus Application

### Features
- Addition, Subtraction, Multiplication, Division
- Square Root calculation
- Divide-by-zero bug fix

### Branches
- `dev` – Development branch for initial code  
- `feature/sqrt` – Feature branch for square root and divide bug fix  
- `main` – Main branch with releases

### Workflow
1. Created `dev` branch and added base CalculatorPlus code.  
2. Implemented `square_root` feature.  
3. Merged `dev` into `main` → **v1.0 release**.  
4. Created `feature/sqrt` branch and fixed divide-by-zero bug.  
5. Opened Pull Request to `dev`, requested review, and merged after approval.  
6. Merged `dev` → `main` → **v2.0 release** with all features and fixes.

---

## Q2: Git LFS Integration

### Steps
1. Installed Git LFS:
```bash
git lfs install
Created branch lfs for large file addition.

Tracked large files:

bash
Copy code
git lfs track "*.zip"
git lfs track "*.mp4"
Added a large file (>200MB):

bash
Copy code
git add largefile.zip
git add .gitattributes
git commit -m "Added large file using Git LFS"
git push -u origin lfs
Verified Git LFS works by cloning the repo elsewhere:

bash
Copy code
git lfs pull
Q3: Geometry Calculator
Features
Calculate area of a Circle

Calculate area of a Rectangle

Workflow with Git Stash
Created branch geometry-calculator for circle area feature.

Partially implemented circle area → stashed changes.

Created branch feature/rectangle-area for rectangle area feature.

Partially implemented rectangle area → stashed changes.

Switched back to geometry-calculator, applied stash, completed circle area → committed and pushed.

Switched to feature/rectangle-area, applied stash, completed rectangle area → committed and pushed.

Opened Pull Requests → merged both into dev → main.

How to Run
CalculatorPlus
bash
Copy code
python calculator.py
Geometry Calculator
bash
Copy code
python geometry_calculator.py
Repository Structure
python
Copy code
git_assignment_HeroVired/
├── calculator.py
├── geometry_calculator.py
├── largefile.zip      # Example large file using Git LFS
├── README.md
└── .gitattributes     # Created by Git LFS
Releases
v1.0: Initial release with basic arithmetic + square root

v2.0: Added divide-by-zero fix and finalized square root feature
