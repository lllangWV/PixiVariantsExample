# Pixi Build System Bug Reproduction

This repository demonstrates a potential issue with the **Pixi** build system.  

## Repository Structure

The repo contains a Python package under `libs/pointops`.  
This package uses `setuptools` to build, but it also needs to compile a `CudaExtension`.  
Because of this, the following must be installed for a successful build:

- **CUDA**  
- **PyTorch**  
- **Ninja**  
- **Python (matching the workspace environment version)**  

---

## Issue 1 — Python Version Mismatch

Pixi’s [workspace variants](https://pixi.sh/latest/build/variants/#lets-get-started) are supposed to ensure that subpackage dependencies are resolved consistently during install/build. In other words, if the workspace specifies `python==3.12`, the subpackage `libs/pointops` should also build against Python 3.12.  

In this project, the relevant configuration looks like this:

`libs/pointops/pixi.toml`:
```toml
[package.host-dependencies]
ninja = "*"
python = "*"        # Important: set to "*"
setuptools = "*"
cuda = "*"
pytorch-gpu = "*"

[package.run-dependencies]
cuda = "*"
pytorch-gpu = "*"
python = "*"        # Important: set to "*"
```

Workspace `pixi.toml`:
```toml
[workspace.build-variants]
cuda = ["12.0"]
pytorch-gpu = [">=2.*"]
python = ["3.11.*", "3.12.*"]
```

Expected behavior:  
```bash
pixi run -e py312 python test.py
```
should build `libs/pointops` with `python==3.12`.

Actual behavior:  
The package is built with `python==3.13` instead.  

---

## Issue 2 — Build Cache Reuse Between Python Versions

When using Pixi with multiple Python versions, the build cache (`.pixi/build`) can cause incorrect reuse of builds.

Steps to reproduce:

1. First run:
   ```bash
   pixi run -e py313 python test.py
   ```
   → This builds `libs/pointops` with Python 3.13 and places it under `.pixi/build`.

2. Then run:
   ```bash
   pixi run -e py312 python test.py
   ```
   → Instead of rebuilding with Python 3.12, Pixi **reuses the previous build** from 3.13.

This leads to incompatibility issues since the built extension is not actually compatible with the active environment’s Python version.

