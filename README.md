# Dimensionality Reduction on Students Dataset

This project explores student academic performance using Principal Component Analysis (PCA) and t-Distributed Stochastic Neighbor Embedding (t-SNE). By reducing high-dimensional grade data (8 subjects) into 2-dimensional visualizations, we can identify patterns, clusters, and academic profiles among students.

## Project Overview

- **Goal**: Apply PCA and t-SNE to visualize and analyze student performance.
- **Dataset**: `student_grades.csv` containing scores for 100 students across 8 subjects:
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

1.  **Data Loading**: Importing the student grades dataset.
2.  **Data Exploration**: Analyzing descriptive statistics and data distributions.
3.  **Data Preprocessing**: Standardizing the features (mean=0, variance=1) for optimal dimensionality reduction.
4.  **PCA Implementation**:
    - Linear dimensionality reduction.
    - Capturing the directions of maximum variance.
    - Measuring explained variance for the principal components.
5.  **t-SNE Implementation**:
    - Non-linear dimensionality reduction.
    - Preserving local structures and revealing natural clusters.
6.  **Visualization**:
    - Comparative plots for PCA and t-SNE results.
    - Interpretation of student groupings.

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

## Usage

Open the Jupyter Notebook:
```bash
jupyter notebook pca_tsne_student_grades.ipynb
```

---
Co-authored by Claude Code.
