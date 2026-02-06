# Cache Simulator with Replacement Policies

##  Project Overview
A Python-based cache memory simulator with graphical interface that models and compares different cache replacement policies. The simulator allows users to configure cache parameters, input memory access traces, and visualize performance metrics through real-time updates and graphs.

## Features
-  **Three Replacement Policies**:
  - **ARC** (Adaptive Replacement Cache) – Dynamically balances recency and frequency
  - **CLOCK** – Approximation of LRU using reference bits
  - **LIFO** (Last-In, First-Out) – Simple stack-based eviction
- **Two Mapping Types**:
  - Direct-mapped
  - Set-associative
-  **Interactive GUI** built with Tkinter
-  **Real-time simulation logging** with hit/miss details
- **Visual results** with bar charts (Matplotlib)
-  **Configurable parameters**: cache size, associativity, trace input
-  **Threaded simulation** for responsive UI


##  Requirements
- Python 3.7+
- Libraries:
  - `tkinter` (usually included with Python)
  - `matplotlib`
  - `collections` (standard library)

Install missing packages with:
```bash
pip install matplotlib
```

## How to Run
Ensure Python is installed.

Run the script:

```bash
python cache_simulator.py
```
Use the GUI to:

Enter memory trace (comma-separated numbers)

Select replacement policy and mapping type

Set cache size and associativity

Click "Start Simulation"

View results in the log panel and graph.

## Authors
- Farah Mašić
- Hatidža Imamović
- Sara Avdić
- Date: May 28, 2025
