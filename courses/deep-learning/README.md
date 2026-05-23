# Deep Learning

## Course Summary

This course was completed as part of the Master’s Degree in Artificial Intelligence program. The linked projects span several deep learning patterns: MNIST digit classification, landmark recognition with custom and transfer-learning CNNs, multilingual movie-review sentiment processing with Transformer-based translation and classification, and face generation with a DCGAN-style PyTorch workflow. The repositories show hands-on neural network training, preprocessing, evaluation, transfer learning, model export, and generative modeling.

## Completed Projects

| Project | Repository | Description |
|---|---|---|
| Project 1 | [Repository](https://github.com/gour6380/Mnist-Digit-Classifier-Pytorch) | Trains a PyTorch neural network for handwritten digit recognition. |
| Project 2 | [Repository](https://github.com/gour6380/LandmarkVisionClassifier) | Recognizes landmarks with custom CNNs and transfer learning. |
| Project 3 | [Repository](https://github.com/gour6380/MultilingualMovieReviewSentiment) | Translates multilingual reviews and classifies sentiment with Transformers. |
| Project 4 | [Repository](https://github.com/gour6380/CelebAFaceGAN) | Generates face-like images with a DCGAN-style PyTorch workflow. |

### Project Details

#### Project 1: MNIST Digit Classifier with PyTorch

**High-level goal:** Build a compact optical-character-recognition workflow that classifies normalized MNIST handwritten digit images into ten classes and compares training choices.

**Technologies used:** Python, PyTorch, torchvision.datasets.MNIST, Jupyter Notebook, tensor conversion, MNIST normalization, multilayer perceptron, train/validation/test split

**Scope:** The repository keeps the full workflow in a single notebook: loading MNIST through torchvision, preprocessing tensors, defining a PyTorch network, training with a reproducible validation split, evaluating on a held-out test set, and comparing two training configurations. It documents the model as a concise proof of concept for handwritten digit recognition.

#### Project 2: Landmark Vision Classifier

**High-level goal:** Predict which landmark appears in an image when location metadata is unavailable, comparing a custom residual CNN against a frozen ResNet34 transfer-learning model.

**Technologies used:** Python 3.13, PyTorch, torchvision, Google Landmarks Dataset v2 subset, custom residual CNN, ResNet34 transfer learning, TorchScript, ipywidgets, CUDA/MPS/CPU device selection

**Scope:** The repository implements a 50-class landmark classifier with resize/crop/normalization transforms, random augmentation, a from-scratch residual model, a transfer-learning notebook, training and checkpoint helpers, and TorchScript-compatible predictor export. It reports 66% test accuracy for the scratch model and 73% for the ResNet34 transfer-learning path, plus an upload demo that returns top-5 landmark predictions.

#### Project 3: Multilingual Movie Review Sentiment

**High-level goal:** Analyze sentiment across English, French, and Spanish movie reviews by translating non-English synopses and reviews into English before applying pretrained sentiment classification.

**Technologies used:** Python, Jupyter Notebook, pandas, Hugging Face Transformers, MarianMT translation models, pretrained Transformer sentiment model, CSV movie-review datasets

**Scope:** The notebook combines three language-specific CSV files into a consistent schema, translates French and Spanish text to English, runs Transformer-based sentiment analysis, and writes a final CSV with 30 processed movie entries. The work emphasizes practical multilingual preprocessing and use of pretrained NLP models rather than building a sentiment model from scratch.

#### Project 4: CelebA Face GAN

**High-level goal:** Train a DCGAN-style PyTorch model on a processed CelebA subset to generate synthetic face-like images while documenting common GAN training tradeoffs.

**Technologies used:** Python, PyTorch, Jupyter Notebook, CelebA image data, map-style dataset class, DCGAN-style generator and discriminator, latent noise vectors, image normalization to [-1, 1]

**Scope:** The project covers dataset loading, preprocessing, model definition, unit checks for the dataset/generator/discriminator, adversarial training, and generated-sample visualization. The README frames the outputs as recognizable face-like images while also noting practical GAN issues such as instability and imperfect samples.

## Certificate

![Certificate](../../certificates/images/deep-learning.png)
