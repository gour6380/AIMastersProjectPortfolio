# AWS Machine Learning Engineer Nanodegree

## Course Summary

This course was completed as part of the Master’s Degree in Artificial Intelligence program. The linked projects show the AWS machine learning lifecycle across satellite land-use classification, bike-sharing demand forecasting, serverless image-classification inference, Food-101 SageMaker training and deployment, and dog-breed MLOps. The repositories emphasize managed training, hyperparameter tuning, feature engineering, endpoint deployment, Lambda and Step Functions orchestration, monitoring, and production-style operational controls.

## Completed Projects

| Project | Repository | Description |
|---|---|---|
| Capstone | [Repository](https://github.com/gour6380/EuroSATLandUseBenchmark) | Benchmarks land-use classification models on Sentinel-2 imagery. |
| Project 1 | [Repository](https://github.com/gour6380/BikeSharingDemandAutoGluon) | Forecasts hourly rental demand with AutoML and temporal features. |
| Project 2 | [Repository](https://github.com/gour6380/SconesImageClassificationWorkflow) | Operationalizes image classification with SageMaker, Lambda, and Step Functions. |
| Project 3 | [Repository](https://github.com/gour6380/Food101SageMakerClassifier) | Fine-tunes and deploys a Food-101 classifier with SageMaker. |
| Project 4 | [Repository](https://github.com/gour6380/SageMakerDogBreedMLOps) | Documents an AWS MLOps deployment path for dog-breed classification. |

### Project Details

#### Capstone: EuroSAT Land Use Benchmark

**High-level goal:** Benchmark deep learning approaches for EuroSAT land-use classification across RGB, full-band, and enhanced Sentinel-2 imagery configurations.

**Technologies used:** Python, PyTorch, Jupyter Notebook, Sentinel-2 EuroSAT imagery, MLP and CNN baselines, ResNet-50 transfer learning, hybrid CNN-attention model, test-time augmentation, Grad-CAM

**Scope:** The repository compares simple baselines, transfer learning, and post-hoc enhancement techniques through notebooks and reusable modules for dataset loading, augmentation, training, evaluation, TTA, explainability, and error analysis. The README reports the strongest pipeline as a pretrained ResNet-50 with test-time augmentation, reaching 98.60% test accuracy.

#### Project 1: Bike Sharing Demand Forecasting with AutoGluon

**High-level goal:** Predict hourly bike rental counts for the Kaggle bike-sharing demand task by improving an AutoGluon baseline with datetime feature engineering and tuned ensembling.

**Technologies used:** Python 3.13, AWS SageMaker Studio, Jupyter Notebook, AutoGluon TabularPredictor, Bayesian hyperparameter search, bagging, stacking, log-transformed target, Kaggle submission files

**Scope:** The notebook removes leakage columns, trains a baseline AutoML regressor, extracts hour/day/month/year features from `datetime`, and tunes stacked ensembles across neural, tree-based, and linear model families. It clips predictions to non-negative values, produces competition-ready submissions, and records score plots and a best public Kaggle score of 0.42538.

#### Project 2: Scones Image Classification Workflow

**High-level goal:** Classify bicycle versus motorcycle images from CIFAR-100 and operationalize inference through a monitored Lambda and Step Functions workflow.

**Technologies used:** Python, Jupyter Notebook, AWS SageMaker built-in image classification, Amazon S3, AWS Lambda, AWS Step Functions, SageMaker Model Monitor, boto3, sagemaker SDK, Pillow, CIFAR-100

**Scope:** The notebook filters CIFAR-100 to bicycle and motorcycle classes, exports images and `.lst` metadata to S3, trains and deploys a SageMaker endpoint with data capture, and validates inference on held-out images. Three Lambda functions serialize S3 images, call the endpoint, and filter low-confidence predictions, while Model Monitor capture data is used for confidence-over-time visualization.

#### Project 3: Food-101 Image Classification with AWS SageMaker

**High-level goal:** Fine-tune a Food-101 image classifier on SageMaker while demonstrating managed training, hyperparameter tuning, Debugger instrumentation, deployment, and endpoint validation.

**Technologies used:** Python, AWS SageMaker, PyTorch, pretrained ResNet, Food-101 dataset, Amazon S3 staging, SageMaker Hyperparameter Tuning, SageMaker Debugger, real-time endpoints, `hpo.py`, `train_model.py`, `inference.py`

**Scope:** The notebook checks for Food-101 in S3, downloads and syncs the dataset when needed, runs HPO over learning rate, batch size, momentum, weight decay, and backbone freezing, then retrains the best configuration with Debugger hooks and validation-aware checkpointing. It deploys the trained model to a SageMaker real-time endpoint, sends a sample inference request, and cleans up endpoint resources.

#### Project 4: SageMaker Dog Breed MLOps

**High-level goal:** Move a 133-class dog-breed image classifier from SageMaker and EC2 training into a production-style AWS inference path with Lambda invocation and scaling controls.

**Technologies used:** Python, AWS SageMaker, PyTorch, ResNet-50 transfer learning, Amazon S3, EC2 g4dn.xlarge, SageMaker HPO, multi-instance training, Lambda, IAM, endpoint auto-scaling, provisioned concurrency

**Scope:** The repository documents a SageMaker notebook workflow for dataset staging, HPO, multi-instance training, endpoint testing, plus an alternative standalone EC2 training path. It includes endpoint invocation through Lambda, raw JPEG and image-URL request handling, IAM review notes, provisioned Lambda concurrency, SageMaker endpoint auto-scaling, and captured operational evidence rather than unsupported accuracy claims.

## Certificate

![Certificate](../../certificates/images/aws-machine-learning-engineer-nanodegree.png)
