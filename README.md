# Machine Learning-Based Epileptic Seizure Detection Using EEG Signals

This project focuses on developing a machine learning-based approach for detecting epileptic seizures using Electroencephalography (EEG) signals. Epilepsy is a neurological disorder associated with abnormal electrical activity in the brain, and EEG recordings provide valuable information for identifying seizure-related patterns.

The project uses the publicly available CHB-MIT Scalp EEG Database from PhysioNet. EEG recordings are processed and divided into shorter segments, from which numerical features are extracted. These features include statistical measurements, signal variations, and frequency-band power calculated using Welch's method.

Five machine learning algorithms are investigated and compared: Logistic Regression, K-Nearest Neighbors (KNN), Random Forest, Support Vector Machine (SVM), and Ridge Classifier. Each model is trained to classify EEG segments into two categories: seizure and non-seizure.

Model performance is evaluated using accuracy, precision, recall, and F1-score. In the reported experiment, KNN achieved the highest F1-score of 78.95%, with 99.72% accuracy and 93.75% precision.

The project also includes visualizations such as model performance comparisons, confusion matrices, and feature importance plots to help interpret the experimental results.

This work demonstrates how machine learning can be applied to EEG signal analysis. However, the experiment uses recordings from a single case, so further testing with additional subjects and independent datasets is necessary before considering broader applications. The project is intended for research and educational purposes, not clinical diagnosis.
