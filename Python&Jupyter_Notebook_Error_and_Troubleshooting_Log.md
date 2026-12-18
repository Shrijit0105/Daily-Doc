# Python & Jupyter Notebook - Error and Troubleshooting Log

**Date:** 18 December 2026  
**Environment:** Windows PowerShell  
**Python Version:** 3.15.2  
**Purpose:** Documenting Python environment configuration, Jupyter Notebook execution and ML package installation issues.

---

## 1. Python Command Not Recognized

**Error:**
```text
python : The term 'python' is not recognized as the name
of a cmdlet, function, script file, or operable program.
```

**Cause:**
- Python executable was not accessible through the system's command lookup.
- Python installation directory was missing from the effective PATH or the terminal had not refreshed its environment variables.

**Solution:**

Add the following directories to User PATH:

```text
C:\Users\USER\AppData\Local\Python\bin

C:\Users\USER\AppData\Local\Python\pythoncore-3.15-64

C:\Users\USER\AppData\Local\Python\pythoncore-3.15-64\Scripts
```

Refresh PowerShell:

```powershell
$env:Path = [Environment]::GetEnvironmentVariable("Path", "Machine") + ";" + [Environment]::GetEnvironmentVariable("Path", "User")
```

**Verification:**

```powershell
python --version
```

Expected output:

```text
Python 3.15.2
```

---

## 2. Jupyter Executable Blocked by Windows Application Control

**Error:**

```text
Program 'jupyter.exe' failed to run:
An Application Control policy has blocked this file.
```

**Cause:**

Windows Application Control prevented the Jupyter executable from running.

**Investigation:**

Check Windows Event Viewer:

```text
Applications and Services Logs
    Microsoft
        Windows
            CodeIntegrity
                Operational
```

PowerShell command:

```powershell
Get-WinEvent -LogName "Microsoft-Windows-CodeIntegrity/Operational" -MaxEvents 15 |
Select-Object TimeCreated, Id, Message |
Format-List
```

**Status:** Requires further investigation of the Windows security policy.

---

## 3. Python Installation Verification

Although PowerShell could not initially recognize Python, the executable was present.

**Verification command:**

```powershell
Test-Path "C:\Users\USER\AppData\Local\Python\pythoncore-3.15-64\python.exe"
```

**Output:**

```text
True
```

Direct execution:

```powershell
& "C:\Users\USER\AppData\Local\Python\pythoncore-3.15-64\python.exe" --version
```

**Output:**

```text
Python 3.15.2
```

**Conclusion:**

Python was installed correctly. The initial problem concerned command accessibility rather than a missing Python installation.

---

## 4. Scikit-learn Installation Error

**Error:**

```text
The 'sklearn' PyPI package is deprecated.

Use 'scikit-learn' rather than 'sklearn' for pip commands.

ERROR: Failed to build 'sklearn' when getting requirements to build wheel.
```

**Cause:**

The `sklearn` package on PyPI is deprecated as an installation target.

**Incorrect command:**

```powershell
pip install sklearn
```

**Correct command:**

```powershell
python -m pip install scikit-learn
```

**Verification:**

```powershell
python -m pip show scikit-learn
```

**Python import:**

```python
import sklearn

from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import accuracy_score
```

**Important distinction:**

| Operation | Package name |
|---|---|
| pip installation | scikit-learn |
| Python import | sklearn |

---

## 5. General Troubleshooting Commands

Useful commands for diagnosing the Python environment:

```powershell
# Check Python version
python --version

# Check pip version
python -m pip --version

# Check Jupyter installation
python -m pip show notebook

# Check IPython kernel
python -m pip show ipykernel

# Check Jupyter version
jupyter --version

# Check Python executable location
where.exe python

# Check Jupyter executable location
where.exe jupyter

# List installed packages
python -m pip list

# Upgrade pip
python -m pip install --upgrade pip
```

---

## 6. Current Troubleshooting Summary

| Issue | Finding / Status |
|---|---|
| Python installation | Verified working |
| Python version | 3.15.2 |
| Python PATH | Configuration attempted |
| Jupyter installation | Installation completed |
| Jupyter execution | Blocked by Application Control |
| Scikit-learn error | Correct package identified |
| Windows security policy | Further investigation required |

---

## 7. Lessons Learned

1. Installing Python does not automatically guarantee that its executable is accessible through PowerShell.
2. PATH variables determine how Windows locates executable commands.
3. Installing a Python package and importing it are two different operations.
4. The PyPI installation name can differ from the Python import name.
5. Windows Application Control restrictions should be investigated rather than bypassed blindly.
6. Python version compatibility matters when working with scientific computing and machine learning libraries.

**Final Note:** Keep this document updated whenever a new environment configuration issue, installation error or troubleshooting solution is encountered.
