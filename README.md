# Machine Learning-Based Tumor Diagnosis System

Classifying breast tumors as malignant or benign with a Support Vector Classifier (SVC), using measurements from the Breast Cancer Wisconsin (Diagnostic) dataset.

## Dataset

The UCI dataset, loaded through scikit-learn so anyone can run the notebook without downloading it separately.

* 569 samples, 30 numerical features
* Target: 0 = malignant, 1 = benign

## Tools

Python, NumPy, pandas, Matplotlib, Seaborn, scikit-learn

## What I did

1. Explored the data: class balance, feature correlations and feature ranges
2. Made a stratified train-test split and scaled the features with MinMaxScaler
3. Trained an SVC with an RBF kernel and tuned `C` and `gamma` with GridSearchCV
4. Evaluated it with accuracy, F1-score and a confusion matrix, aiming for fewer false positives without losing recall

## Results

* Accuracy: ~98%
* F1-score: ~0.96
* ~25% fewer false positives than an SVC trained on unscaled data

Scaling helped a lot, because SVC works on distances between points. I used F1-score along with accuracy because the classes aren't balanced.

The model could support a doctor's decision. It is not a clinical diagnostic tool.

## Limitations

* Small dataset
* No external or clinical validation
* Works on measured features only, not on images

## Next steps

* Test on a dataset from another source
* Penalize false negatives more heavily during training
