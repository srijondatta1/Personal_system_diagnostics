# System Diagnostics Scripts

A collection of Python utility scripts (provided as Jupyter Notebooks) designed to diagnose system configurations, check Python environments, and extract hardware or software information.

## 🚀 Scripts Overview

This repository contains several standalone scripts for different diagnostic tasks.

### 1. `Python_env_check_extensive.ipynb`

A comprehensive health-check script for a scientific, data science, or GIS Python environment.

**Key Features:**
* **Broad Checks:** Tests for libraries in Data Science (NumPy, Pandas, Sklearn), Deep Learning (PyTorch, CUDA), and GIS/Hydrology (GeoPandas, Rasterio, Pysheds, etc.).
* **Summary Table:** Generates a color-coded summary table in your console showing the `SUCCESS`, `FAIL`, or `WARNING` status for each check.
* **Installation Helper:** Automatically prints `pip` and `conda` installation commands for any packages that failed to import, helping you quickly repair your environment.

### 2. `BIOS_info_extractor.ipynb`

A **Windows-only** script to extract detailed system and hardware information.

**Key Features:**
* **WMI-Powered:** Uses Windows Management Instrumentation (WMI) via `pywin32` to query system hardware directly.
* **Key Information:** Retrieves:
    * **BIOS:** Version, Manufacturer, and Release Date.
    * **Motherboard:** Manufacturer and Product Name.
    * **System:** OS Architecture.
* **Dependency:** Requires the `pywin32` package.

### 3. `Dotnet_framework_infor_extractor.ipynb`

A **Windows-only** script to inventory all installed .NET versions, which is extremely useful for development and build server setup.

**Key Features:**
* **Comprehensive Scan:**
    * Checks the Windows Registry for older **.NET Framework** versions (e.g., 4.8).
    * Runs `dotnet` CLI commands to list all installed **.NET SDKs** (e.g., 6.0, 8.0).
    * Lists all installed **.NET Runtimes**.
* **Download Checklist:** Compares your installed versions against a "wanted" list defined in the script (e.g., LTS 8.0, LTS 6.0) and prints a checklist of what you have and what you're missing, complete with download links.
* **Detailed Report:**Presents all found versions in a clean, pivoted table.

### 4. `Python_env_check_No PyTorch.ipynb`

A lightweight, simplified version of the extensive check. It's ideal for a basic data science environment that doesn't use deep learning.

**Key Features:**
* **Core Focus:** Checks only the fundamental data science stack: **NumPy**, **Pandas**, and **Scikit-learn**.
* **Simple Output:** Prints a simple "✅" or "❌" status for each library.

## Usage

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/system-diagnostics-scripts.git](https://github.com/your-username/system-diagnostics-scripts.git)
    cd system-diagnostics-scripts
    ```

2.  **Install requirements:**
    These scripts have minimal dependencies, but the BIOS checker requires `pywin32` on Windows.
    ```bash
    pip install -r requirements.txt
    ```

3.  **Run the scripts:**
    The scripts are `.ipynb` files, so they are best run in a Jupyter environment (like Jupyter Lab, Jupyter Notebook, or VS Code).

    You can also convert them to standard Python scripts (`.py`) using `nbconvert`:
    ```bash
    jupyter nbconvert --to script Python_env_check_extensive.ipynb
    python3 Python_env_check_extensive.py
    ```

---

## ⚠️ Development Philosophy & AI Acknowledgment

**As the primary maintainer, my goal for this project was to develop a robust and reliable toolkit of system diagnostic utilities.**

The development of these scripts was assisted by Large Language Models (LLMs), including **Gemini, ChatGPT, Claude, and Copilot**, in addition to standard open-source documentation. This project demonstrates a modern, efficient method for building system-level utilities and diagnostic tools.
