# PAI Assignment 1: Student Marks Analysis

| Student | Name | ID |
|---|---|---|
| 1 |Syed Muhammad Asadullah | CSD-241063 |
| 2 |Abdullah Khan | CSD-241014 |

## Part (a): Virtual environment

Commands used (Windows PowerShell):

```powershell
pip install uv
mkdir pai-a1
cd pai-a1
uv venv
.venv\Scripts\activate
```

**Why is a virtual environment needed?**
It gives each project its own separate libraries, so one project's versions cannot break another project.
It also lets anyone rebuild the same setup on another computer using requirements.txt.

## Part (b): Libraries

```powershell
uv pip install numpy pandas matplotlib ipykernel
uv pip install "pandas==2.3.3"
uv pip freeze > requirements.txt
python check_env.py
```

Note: pandas 3.1.2 was blocked by Windows Application Control, so pandas 2.3.3 was installed instead.