# Wealth Projection Monte Carlo

This repository contains a stochastic financial simulation tool designed to model wealth accumulation and expense variance. The project moves beyond linear forecasting by using Monte Carlo methods to stress-test financial plans against random negative events (shocks).

## Core Logic

The simulation operates on a monthly basis, generating multiple independent "scenarios" to observe the variance in financial outcomes.

### 1. Income and Recurring Costs
The model establishes a baseline using a fixed monthly salary and predictable recurring expenses. It also accounts for periodic bonuses that increase the cash flow at specific intervals.

### 2. Stochastic Shock Modeling
To simulate real-world volatility, the tool introduces random financial shocks. Each month, the system determines if an unexpected expense occurs based on a probability percentage. If a shock occurs, its cost is randomly selected from a defined range (minimum to maximum).

Formula logic:
Monthly Net Savings = Income - (Fixed Expenses + Random Shock)

### 3. Scenario Analysis
By running hundreds or thousands of these simulated "lives," the tool identifies the statistical spread of wealth. It specifically highlights the "Worst Case" scenario—the simulation that resulted in the highest total expenses—to help users evaluate their financial margin of safety.

---

## Technical Requirements

The tool is implemented as a Jupyter Notebook and uses interactive widgets for real-time adjustments.

### Dependencies
* NumPy: For vectorized calculations and random number generation.
* Matplotlib: For generating the scenario comparison and net savings charts.
* Ipywidgets: To provide the interactive user interface (tabs and sliders).

---

## Installation and Execution

1. Clone the repository:
   git clone [https://github.com/fabianimarco98/wealth_projection_mc.git](https://github.com/fabianimarco98/wealth_projection_mc.git)

2. Install the necessary libraries:
   pip install numpy matplotlib ipywidgets

3. Launch the notebook:
   Open wealth_projection_mc_v2.ipynb in JupyterLab, VS Code, or Google Colab.

---

## Features

* Interactive Interface: Use tabs (Macro, Recurring, Shocks) to configure parameters without touching the code.
* Visualization: View multiple potential expense trajectories overlaid against your income path.
* Stress Testing: A dedicated bar chart visualizes the worst-case scenario, showing exactly which months result in a negative cash flow.

---

## Limitations and Assumptions

* Event Independence: The model assumes that a financial shock in one month does not increase the probability of a shock in the following month.
* Inflation: The simulation does not automatically adjust for inflation. Users should input "real" rates (nominal rates adjusted for expected inflation) for long-term accuracy.
* Parameter Sensitivity: The reliability of the projection is entirely dependent on the accuracy of the input probability and shock magnitude.

---

### Critical Thinking Check
The value of this tool is not in predicting the future, but in identifying the breaking point of a financial plan. When analyzing the output, look at the frequency and depth of the red bars in the net savings plot. If the worst-case cumulative loss exceeds your available liquidity, the plan is fragile regardless of the "average" outcome.