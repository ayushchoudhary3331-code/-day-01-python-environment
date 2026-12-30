Day 1 – Python Environment Setup for Data Pipelines

Project Overview

This project covers Python environment setup using Conda, virtual environment creation, essential data science packages, and JupyterLab.

Tools Used

- Python 3.11
- Conda (Miniforge)
- JupyterLab 4.7.0
- NumPy
- Pandas
- Matplotlib
- IPykernel
- Google Colab

1. Install Conda

Miniforge was installed in the Google Colab runtime.

2. Create Conda Environments

conda create -p /content/data-pipeline python=3.11 -y
conda create -p /content/practice python=3.11 -y

3. Install Packages

conda install -p /content/data-pipeline pandas numpy matplotlib jupyterlab ipykernel -y

4. Verify Installation

/content/data-pipeline/bin/python --version
/content/data-pipeline/bin/jupyter lab --version

5. Start JupyterLab

/content/data-pipeline/bin/jupyter lab --allow-root --no-browser --port=8888

6. Run the Notebook

Open "day1_practice.ipynb" in Google Colab or JupyterLab and execute the cells.

Learning Outcomes

- Installed Conda using Miniforge.
- Created separate Python environments.
- Installed and verified data-processing packages.
- Installed and started the JupyterLab server.
- Practised Python, NumPy and Pandas.

Note

The Conda environments were created inside Google Colab's temporary runtime. They may need to be recreated after a runtime reset.


Day -1 Task -3

NumPy Vector Calculations

Objective

Perform numerical and linear algebra operations using NumPy.

Features

- One-dimensional and two-dimensional arrays
- Vector addition and subtraction
- Element-wise multiplication
- Dot product
- Matrix multiplication
- Matrix transpose
- Determinant and inverse
- Input validation

Technologies

- Python
- NumPy
- Google Colab

How to Run

1. Open Google Colab.
2. Upload numpy_calculations.ipynb.
3. Run all cells sequentially.

Result

Successfully implemented NumPy vector calculations and linear algebra operations.

Author

Ayush Choudhary