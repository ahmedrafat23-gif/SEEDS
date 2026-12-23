# Seeds Classification

A machine learning project that predicts the class of a wheat kernel (**1**, **2** or **3**) from measurements of its size and shape. It is a supervised, multiclass classification problem.

## Files

| File | Description |
|---|---|
| `Seeds_ML_Project-FV.ipynb` | Code, outputs and explanations |
| `Seeds.csv` | Dataset |
| `Seeds_Project_Report.pdf` | Project report |

## Dataset

210 wheat kernels, perfectly balanced (70 per class), with no missing values or duplicated rows.

| Features | Label |
|---|---|
| Area, Perimeter, Compactness, Kernel_Length, Kernel_Width, Asymmetry_Coefficient, Kernel_Groove_Length | Class |

## Workflow

1. Load and explore the data.
2. Separate the features (X) from the label (y).
3. Split into 70% training and 30% testing (`random_state=42`).
4. Train Gaussian Naive Bayes and Logistic Regression (`max_iter=1000`).
5. Compare train and test accuracy.
6. Check robustness with 10 different splits.

## Results

| Model | Train accuracy | Test accuracy |
|---|---|---|
| Naive Bayes | 0.925 | 0.873 |
| Logistic Regression | 0.946 | 0.921 |

Logistic Regression performed better on the test set (58 of 63 correct, against 55). Over 10 different splits, the average test accuracy was 0.935 for Logistic Regression and 0.908 for Naive Bayes.

## How to Run

The notebook `Seeds_ML_Project-FV.ipynb` was written for Google Colab.

1. Open the notebook in Colab.
2. Upload `Seeds.csv` from this repository to your Google Drive at `MyDrive/ml_project/Seeds.csv`.
3. Run all cells.

To run it locally, install the libraries, remove the Google Drive cell, and change the path in `pd.read_csv` to `"Seeds.csv"`.

```bash
pip install pandas scikit-learn notebook
```

## Team

- Ahmed Rafat, Team Leader ([@ahmedrafat23-gif](https://github.com/ahmedrafat23-gif))
- Ahmed Shalaby ([@ahmedshlpy2026](https://github.com/ahmedshlpy2026))
- Ahmed AbdEla3aty ([@ahmedapdou21-tech](https://github.com/ahmedapdou21-tech))
- Ibrahim Amr ([@EbrahemAmr1](https://github.com/EbrahemAmr1))
- Ahmed Khaled ([@ahmed2008-code](https://github.com/ahmed2008-code))
