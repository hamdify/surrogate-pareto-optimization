# Decoupling Simulation from Architectural Design Exploration

Companion repository for the paper:
**"Decoupling Simulation from Architectural Design Exploration: 
A Surrogate Modeling Approach for Continuous Pareto Optimization"**
Hamdi Cakir, Can Uzun

Publication Link: https://papers.cumincad.org/cgi-bin/works/paper/ecaade2026_470

## Overview
This repository contains the training dataset, Grasshopper parametric 
definition, and Python notebooks used to train and analyze the Random 
Forest surrogate model described in the paper.

## How to Reproduce
 (If you are only wondering about the study, you may check the paper and presentation only)
 - Download and open the GH file under /grasshopper 
 - Run the Colibri iterator with desired set, export CSV 
 - Run the .ipynb files under Google Colab, feed the exported CSV file.
 If no newly iterated set is generated, you may use /Colibri-Iterations/Minimum-Viable-Dataset file
 - Run each cell with desired CSV file, check analyses reports. 

## Repository Structure
- `assets/` — Training dataset (minimum viable dataset) and NSGA-II generation outputs
- `grasshopper/` — Parametric definition file (.gh)
- `notebooks/` — Model training and analysis notebooks

## Requirements

### Grasshopper
- Rhinoceros 7
- Grasshopper + Rhino 7
- Plugins: Colibri, Octopus

### Python
```
pip install -r requirements.txt
```

### Running in Google Colab
Click "Open in Colab" on any notebook file, then run the setup cell 
at the top to clone the repository and set paths.

## Citation
If you use this repository, please cite.

## License
MIT
```

---

**requirements.txt**
```