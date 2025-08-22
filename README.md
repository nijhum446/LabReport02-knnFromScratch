# LabReport02 - KNN from Scratch

This project implements the K-Nearest Neighbors (KNN) algorithm **from scratch** in Python, along with custom evaluation metrics (accuracy, confusion matrix, precision, recall, and F1-score). The classifier is applied to both the Iris dataset and a custom News dataset. Results are compared against scikit-learn's KNN implementation.

---

## Dataset Sources

- **Iris dataset**: Loaded directly from `sklearn.datasets`
- **News dataset**: A custom CSV file (`news.csv`) containing two columns:
  - `text` → news article or headline text  
  - `label` → category (e.g., politics, sports, business, tech)

---

## Preprocessing

- For the **Iris dataset**, no preprocessing is required (features are numeric).  
- For the **News dataset**:
  - Text was vectorized using **TF-IDF** (`max_features=500`) to convert words into numerical features.
  - Labels were encoded using `LabelEncoder` to map text categories to integers.
- Data was split into training and testing sets using multiple test ratios (0.2 and 0.3).
- Optimal **k** value was determined by testing k = {1, 3, 5, 7}.

---

## How to Run the Notebook

1. Open **Google Colab**.  
2. Upload the `LabReport02_knnFromScratch.ipynb` notebook.  
3. Upload your `news.csv` file when prompted (must have columns `text` and `label`).  
4. Run all cells in order. The notebook will:
   - Implement KNN and metrics from scratch
   - Train/evaluate on Iris and News datasets
   - Compare results with scikit-learn's KNN

---

## Best k and Performance Results

### Iris Dataset
- **Best k:** *(replace with your result)*  
- **Best test split:** *(replace with your result)*  
- **Accuracy:** *(replace with your result)*  
- **Precision / Recall / F1:** *(replace with your result)*  

### News Dataset
- **Best k:** *(replace with your result)*  
- **Best test split:** *(replace with your result)*  
- **Accuracy:** *(replace with your result)*  
- **Precision / Recall / F1:** *(replace with your result)*  

---

## Comparison with scikit-learn KNN

- Both datasets were also evaluated using scikit-learn's `KNeighborsClassifier` for the best k and split ratio.
- Results are compared to ensure the custom KNN implementation is correct.

---

## Files in This Repository

- `LabReport02_knnFromScratch.ipynb` → Colab notebook with all code  
- `news.csv` → Custom dataset (not required if using your own)  
- `README.md` → This file summarizing the project  

---
