# Calculator

A simple Python calculator that demonstrates basic arithmetic and a Git branch
workflow.

## Run

```powershell
python calculator.py
```

Expected output:

```text
Addition: 15
Subtraction: 5
Multiplication: 50
Division: 2.0
```

## Git workflow

- `main` contains the verified project.
- `develop` is the integration branch.
- `feature` demonstrates a feature change.
- A deliberate conflict was created by changing the value of `a` differently
  on `develop` and `feature`. It was resolved on `develop`, retaining `a = 10`
  so the calculator produces the expected output.
