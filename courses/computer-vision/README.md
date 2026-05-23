# Computer Vision

## Course Summary

This course was completed as part of the Master’s Degree in Artificial Intelligence program. The linked projects cover visual perception and spatial reasoning through facial keypoint detection, COCO image captioning, and landmark-based robot SLAM. The repositories combine classical computer vision, CNN-based feature learning, CNN-LSTM caption generation, noisy sensor modeling, and graph-based localization and mapping workflows.

## Completed Projects

| Project | Repository | Description |
|---|---|---|
| Project 1 | [Repository](https://github.com/gour6380/FacialKeypointDetectionPipeline) | Detects facial landmarks with OpenCV localization and CNN prediction. |
| Project 2 | [Repository](https://github.com/gour6380/CocoImageCaptioning) | Generates natural-language captions from images with a CNN-LSTM model. |
| Project 3 | [Repository](https://github.com/gour6380/LandmarkRobotSLAM) | Estimates robot paths and landmark positions with Graph SLAM. |

### Project Details

#### Project 1: Facial Keypoint Detection Pipeline

**High-level goal:** Predict 68 facial landmark coordinates for detected faces and apply those keypoints to full images with classical face detection plus CNN inference.

**Technologies used:** Python, PyTorch, OpenCV, Jupyter Notebook, Haar-style face detection, custom CNN, facial keypoint dataset, image preprocessing utilities

**Scope:** The repository combines OpenCV-based face localization with a PyTorch keypoint model trained on face crops, then applies predicted landmarks back to full images. It includes notebook experimentation, reusable preprocessing utilities, a custom CNN architecture, model training, inference, and visualization of landmark predictions.

#### Project 2: COCO Image Captioning with ResNet-18 and LSTM

**High-level goal:** Generate natural-language captions for MS COCO images by combining a pretrained CNN image encoder with an LSTM sequence decoder.

**Technologies used:** Python 3.13, PyTorch, torchvision, MS COCO, pretrained ResNet-18 encoder, single-layer LSTM decoder, 512-dimensional embeddings, NLTK, pycocotools, greedy inference, Apple MPS support

**Scope:** The project walks through COCO dataset inspection, vocabulary creation, training loaders, encoder-decoder setup, model training, and test-image caption generation across four notebooks. It includes reusable `EncoderCNN` and `DecoderRNN` modules, validation caption export utilities, saved HTML notebooks, `vocab.pkl`, and validation metrics including BLEU, ROUGE-L, and CIDEr.

#### Project 3: Landmark Robot SLAM

**High-level goal:** Estimate a robot’s trajectory and landmark positions from noisy motion and sensor measurements in a simulated 2D grid world.

**Technologies used:** Python, Jupyter Notebook, Graph SLAM, omega and xi constraint matrices, simulated grid world, noisy motion updates, landmark sensing

**Scope:** The repository implements the completed `sense` logic and a Graph SLAM notebook that accumulates inverse-noise-weighted motion and measurement constraints, then solves `mu = inv(omega) * xi` for robot poses and landmark locations. It captures the Udacity landmark detection and robot tracking workflow with exploratory notebooks and simulation support.

## Certificate

![Certificate](../../certificates/images/computer-vision.png)
