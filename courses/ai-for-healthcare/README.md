# AI for Healthcare

## Course Summary

This course was completed as part of the Master’s Degree in Artificial Intelligence program. The linked projects apply AI to healthcare-oriented workflows, including pneumonia detection from chest X-rays, hippocampus segmentation and volume estimation from MRI data, patient selection modeling for a diabetes drug trial, and wearable pulse-rate analytics. They emphasize medical data preprocessing, clinical workflow checks, model validation, segmentation and classification, signal processing, and cautious interpretation of healthcare model outputs.

## Completed Projects

| Project | Repository | Description |
|---|---|---|
| Project 1 | [Repository](https://github.com/gour6380/PneumoniaCXRDetection) | Screens chest X-rays for pneumonia with clinical workflow checks. |
| Project 2 | [Repository](https://github.com/gour6380/Hippocampus-Volume-Segmentation) | Segments hippocampus MRI volumes and estimates volume for PACS integration. |
| Project 3 | [Repository](https://github.com/gour6380/DiabetesTrialPatientSelection) | Models patient eligibility for a hypothetical diabetes drug trial. |
| Project 4 | [Repository](https://github.com/gour6380/WearablePulseRateAnalytics) | Estimates pulse rate from wearable signals and studies clinical trends. |

### Project Details

#### Project 1: Pneumonia CXR Detection

**High-level goal:** Build a pneumonia screening workflow for frontal NIH chest X-rays that combines model training, DICOM validation, and FDA-style documentation for a SaMD scenario.

**Technologies used:** Python 3.13, TensorFlow, Keras, VGG16 transfer learning, NIH ChestXray14, DICOM, ImageDataGenerator, ROC and precision-recall analysis, Apple Silicon Metal/MPS runtime notes

**Scope:** The project explores 112,120 NIH CXR metadata records, removes implausible age outliers, expands multi-label findings, balances pneumonia versus non-pneumonia samples, and trains a VGG16-based binary classifier with augmentation. It validates DICOM modality, body part, view, and age before inference, preprocesses images to 224x224, documents a 0.6 decision threshold, and records precision, recall, F1, confusion matrix, ROC, and clinical limitations.

#### Project 2: Hippocampus Volume Segmentation

**High-level goal:** Segment the right hippocampus from MRI volumes, estimate hippocampal volume, and connect the output to a DICOM/PACS-style clinical workflow.

**Technologies used:** Python, PyTorch, U-Net, Medical Decathlon hippocampus MRI data, NIfTI volumes, DICOM/PACS workflow integration, 3D Dice, Jaccard score

**Scope:** The repository inspects and curates hippocampus MRI image/label pairs, removes outlier volumes, trains a right-hippocampus segmentation model, and evaluates held-out predictions with 3D Dice and Jaccard metrics. It then estimates volume from segmentation masks and demonstrates how the result can be inserted into a radiology workflow through DICOM/PACS-style integration.

#### Project 3: Diabetes Trial Patient Selection

**High-level goal:** Select candidate patients for a hypothetical Phase III diabetes drug trial by predicting whether they are likely to remain hospitalized for at least five days.

**Technologies used:** Python, pandas, TensorFlow, TensorFlow Data Validation, synthetic course-modified UCI Diabetes 130-US hospitals data, EHR feature engineering, probabilistic regression modeling

**Scope:** The project reduces clinical records to one first encounter per patient to limit leakage, maps granular NDC medication codes to generic drug names, engineers demographics, diagnosis, medication, and utilization features, and trains a probabilistic model for `time_in_hospital`. The workflow supports trial-selection review with structured patient features and model-output interpretation rather than direct clinical decision-making.

#### Project 4: Wearable Pulse Rate Analytics

**High-level goal:** Estimate pulse rate from wrist-wearable PPG and accelerometer signals, then study resting-heart-rate trends in clinical data by age group and sex.

**Technologies used:** Python, NumPy, pandas, SciPy signal processing, PPG, 3-axis accelerometer data, Troika dataset, CAST/CRISDB clinical data, confidence-ranked evaluation

**Scope:** The repository extracts frequency-domain pulse estimates from wearable sensor windows, uses accelerometer data to suppress motion artifacts, ranks estimates by confidence, and evaluates error against reference pulse labels. A second analysis applies related heart-rate analytics to clinical data to examine resting-heart-rate variation across age and sex groups.

## Certificate

![Certificate](../../certificates/images/ai-for-healthcare.png)
