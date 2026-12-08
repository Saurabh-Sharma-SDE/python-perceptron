# Python Perceptron Implementation

A beginner-friendly implementation of a single-layer **Perceptron** classifier in Python using `scikit-learn` on a campus placement dataset (`Placement_Data_Full_Class.csv`), complete with exploratory scatter plots and decision boundary visualization via `mlxtend`[cite: 3, 4, 8, 11, 15].

---

## Project Overview

This repository demonstrates how a single-layer linear classifier behaves on real-world academic placement data:
* **Exploratory Data Analysis:** Visualizing the relationship between Secondary Education (`ssc_p`) and Higher Secondary Education (`hsc_p`) percentages grouped by placement outcome (`status`)[cite: 3].
* **Model Training:** Fitting a `scikit-learn` `Perceptron` model on `ssc_p` and `hsc_p` features to predict placement status (`Placed` vs. `Not Placed`)[cite: 4, 8, 9].
* **Decision Boundary Visualization:** Plotting linear decision regions using `mlxtend.plotting.plot_decision_regions` to inspect class separability[cite: 8, 11].
* **Key Takeaway:** Because the two classes overlap significantly in the raw two-feature space (`ssc_p` vs. `hsc_p`), a single linear hyperplane cannot cleanly separate placed and unplaced candidates without feature scaling or non-linear models[cite: 11].

---

## Repository Structure

```text
python-perceptron/
├── Python-perceptron-Implementation.ipynb   # Main Jupyter Notebook with EDA, model training & plots
├── Placement_Data_Full_Class.csv            # Campus placement dataset
└── README.md                                # Project documentation
