# AI Programming with Python

## Course Summary

This course was completed as part of the Master’s Degree in Artificial Intelligence program. The linked projects show Python-based image classification workflows, including a pretrained CNN comparison for dog and breed recognition and a PyTorch transfer-learning classifier for flower species. Together, the repositories emphasize command-line Python programs, dataset preprocessing, model evaluation, and practical use of pretrained neural network architectures.

## Completed Projects

| Project | Repository | Description |
|---|---|---|
| Project 1 | [Repository](https://github.com/gour6380/Image-Classification-for-a-City-Dog-Show) | Compares pretrained CNN architectures for dog and breed recognition. |
| Project 2 | [Repository](https://github.com/gour6380/image_classifier_project) | Trains and serves a transfer-learning classifier for flower species. |

### Project Details

#### Project 1: Image Classification for a City Dog Show

**High-level goal:** Classify a 40-image pet dataset for a city dog show by identifying dogs versus non-dogs, recognizing dog breeds, and comparing VGG16, AlexNet, and ResNet18 for the same inference workflow.

**Technologies used:** Python, PyTorch, torchvision pretrained models, VGG16, AlexNet, ResNet18, Pillow image preprocessing, ImageNet class labels, `dognames.txt`, shell batch scripts

**Scope:** The repository implements a modular command-line pipeline around `check_images.py`, including argument parsing, filename label extraction, CNN inference, dog-name lookup against 225 ImageNet breed labels, model-comparison statistics, and batch scripts for both provided and uploaded images. The README records the model comparison table and identifies VGG16 as the best-performing option for the included test set.

#### Project 2: Flower Image Classifier

**High-level goal:** Train and use a transfer-learning flower classifier that maps input images to one of 102 flower species with both notebook experimentation and command-line inference paths.

**Technologies used:** Python 3.10+, PyTorch, torchvision model zoo, DenseNet121, VGG13, ResNet variants, data augmentation, `train.py`, `predict.py`, `cat_to_name.json`, checkpointed models

**Scope:** The repository includes an interactive notebook plus training and prediction scripts, with train-validation-test splits, frozen pretrained feature extractors, a custom dropout classifier head, category-to-name mapping, and saved checkpoints. It supports scalable model training from the command line and top-k prediction output for new flower images.

## Certificate

![Certificate](../../certificates/images/ai-programming-with-python.png)
