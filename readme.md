% CSSE 461 Lecture Notebooks
% Winter 2026/27

# Overview

This repository hosts the notebooks and in-class 
codebase for the lectures in CSSE 461. The rest of 
this readme describes how to set up a Python 
environment to run the lecture code repo.

Note that class projects may requirement a different 
environment. The project instructions will guide you 
in setting that up. This readme will get you up and 
running for with the lecture materials in this repo.

The instructions below create a *virtual environment* 
just for running the code in this repository. That way
you can install all sorts of strange packages for this 
course without messing up your system for other classes. 

Computer vision packages can be weird. I strongly 
recommend that you **don't install packages for this 
course to your default system Python**. Instead, use 
one or more virtual environments, per the instructions 
below.

## Path Convention

The notebooks in this repo are meant to be run with the 
working directory set to the repo root.

## uv Setup

You don't need to go install Python. If you already 
have Python installed, these install instructions won't 
interfere with it. This will setup an encapsulated 
virtual environment just for this repo.

### 1. Install uv

**Windows** — open **PowerShell** and paste:
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**macOS / Linux / WSL** — open a terminal and paste:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Then **close the terminal and open a new one** (this matters!). Check it worked:
```
uv --version
```

### 2. Get the course materials

Install [Git](https://git-scm.com/downloads) and run:
```
git clone https://github.com/rhit-csse461/csse461-public-202720.git
cd csse461-public-202720
```

> **Windows Note:** put the folder somewhere like `C:\Users\<you>\cv-course`,
> **not** in OneDrive, Documents, or Desktop. Git and OneDrive don't play nicely together.

### 3. Install everything

From inside the course folder:
```
uv sync
```
This downloads Python and various packages, which takes a few minutes.

### Daily use

Start each command with `uv run`:
```
uv run jupyter lab
uv run python homework1.py
```

**VS Code users:** open the course folder, then choose 
the `.venv` interpreter when prompted (or *Python: 
Select Interpreter* > `.venv`).
