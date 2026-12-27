# Dimensionality Reduction on Students Dataset

This project explores student academic performance using **Principal Component Analysis (PCA)** and **t-Distributed Stochastic Neighbor Embedding (t-SNE)**. By reducing high-dimensional grade data (8 subjects) into 2-dimensional visualizations, we can identify patterns, clusters, and academic profiles among students.

## Project Overview

- **Goal:** Apply PCA and t-SNE to visualize and analyze student performance.
- **Dataset:** `student_grades.csv` containing scores for 100 students across 8 subjects:
  - Math
  - Science
  - Computer Science (CS)
  - Band
  - English
  - History
  - Spanish
  - Physical Education (PhysEd)

## Methodology

The project is implemented in a single Jupyter Notebook (`pca_tsne_student_grades.ipynb`) following these steps:

1. **Imports**: Load pandas, numpy, matplotlib, seaborn, and scikit-learn.
2. **Data Loading**: Importing the student grades dataset (`student_grades.csv`).
3. **Data Exploration**: Descriptive statistics, data types, missing values check, and correlation heatmap.
4. **Data Preprocessing**: Standardizing the features (mean=0, variance=1) for optimal dimensionality reduction.
5. **PCA Implementation**: Linear dimensionality reduction to 2 components with explained variance ratios.
6. **t-SNE Implementation**: Non-linear dimensionality reduction to 2 components with perplexity tuning.
7. **Visualization**: PCA plot, t-SNE plot, and side-by-side comparative plot.
8. **Key Observations**: Comparative summary of PCA vs t-SNE.
9. **Conclusion**: Interpretation of student groupings.

## Results

- **PCA** provides a global view of the variance in student performance, showing how much each component contributes to the overall dataset variability.
- **t-SNE** reveals more distinct local clusters, which can help educators identify groups of students with similar academic strengths and weaknesses.

## Requirements

To run this project, you need the following Python libraries:
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

Install them with:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Usage

Open the Jupyter Notebook:

```bash
jupyter notebook pca_tsne_student_grades.ipynb
```

Or run all cells in any Jupyter-compatible environment (VS Code, JupyterLab, Google Colab, etc.).

## Repository Structure

```
Dimentionality Reduction on Students Dataset/
├── student_grades.csv          # Input dataset (100 students × 8 subjects)
├── pca_tsne_student_grades.ipynb   # Complete notebook (all steps)
└── README.md                   # This documentation
```

---

Co-authored by Claude Code.
