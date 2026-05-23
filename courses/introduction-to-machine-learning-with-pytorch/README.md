# Introduction to Machine Learning with Pytorch

## Course Summary

This course was completed as part of the Master’s Degree in Artificial Intelligence program. The linked projects cover core supervised, deep learning, and unsupervised learning workflows: predicting donor likelihood from census data, training a CNN for CIFAR-10 image classification, and segmenting customers with cleaning, PCA, and K-means clustering. The repositories demonstrate how different model families are selected, trained, evaluated, and interpreted for tabular and image-based problems.

## Completed Projects

| Project | Repository | Description |
|---|---|---|
| Project 1 | [Repository](https://github.com/gour6380/Finding-Donors-for-CharityML) | Uses supervised learning to identify likely donors from census-style features. |
| Project 2 | [Repository](https://github.com/gour6380/Cifar-10-Image-Classifier) | Builds a convolutional image classifier for CIFAR-10 categories. |
| Project 3 | [Repository](https://github.com/gour6380/Unsupervised-Customer-Segments) | Segments customers with cleaning, PCA, and K-means clustering. |

### Project Details

#### Project 1: Finding Donors for CharityML

**High-level goal:** Predict whether individuals from a modified census dataset are likely to earn more than 50K so CharityML can prioritize likely donors for outreach.

**Technologies used:** Python 3.x, Jupyter Notebook, NumPy, pandas, Matplotlib, scikit-learn, `finding_donors.ipynb`, `visuals.py`, `census.csv`

**Scope:** The project uses a roughly 32,000-row census dataset with 13 demographic and employment features, including age, education, occupation, capital gains and losses, hours worked, and native country. The notebook workflow covers data exploration, preprocessing, supervised model training and comparison, tuning, and performance interpretation for donor identification.

#### Project 2: CIFAR-10 Image Classifier

**High-level goal:** Train an in-house convolutional neural network for CIFAR-10 image classification and compare its performance against an external baseline solution.

**Technologies used:** Python, PyTorch 2.9.1, torchvision 0.24.1, CIFAR-10, custom CIFARNet CNN, batch normalization, SGD with momentum, early stopping, random crops, horizontal flips

**Scope:** The repository documents 60,000 32x32 CIFAR-10 images split into training, validation, and test sets, with augmentation and normalization applied before training. It defines a multi-block CNN, trains for up to 80 epochs with warmup and early stopping, stores best and latest checkpoints, and reports 94.77% test accuracy versus a 70% external solution.

#### Project 3: Unsupervised Customer Segments

**High-level goal:** Identify German population segments that resemble existing mail-order customers so future marketing campaigns can target higher-likelihood demographics.

**Technologies used:** Python, Jupyter Notebook, NumPy, pandas, scikit-learn, Matplotlib, Seaborn, PCA, K-means clustering, Arvato/Bertelsmann demographic data

**Scope:** The repository analyzes the `Udacity_AZDIAS_Subset.csv` general-population data and `Udacity_CUSTOMERS_Subset.csv` customer data, each with 85 demographic features plus supporting metadata. The workflow handles missing-value encodings, cleans and scales features, applies PCA for dimensionality reduction, clusters with K-means, and compares customer versus population distributions for marketing insight.

## Certificate

![Certificate](../../certificates/images/introduction-to-machine-learning-with-pytorch.png)
