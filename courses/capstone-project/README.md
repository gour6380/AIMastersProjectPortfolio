# Capstone project

## Course Summary

This course was completed as part of the Master’s Degree in Artificial Intelligence program. The linked repositories combine the final Soybean Crop Intelligence system with supporting portfolio projects in exploratory analysis, statistical testing, tabular classification, plant disease CNN experimentation, face super-resolution, and agentic hardware recommendation. The capstone work emphasizes end-to-end AI system design, including dataset preparation, computer vision models, super-resolution, local resource grounding, chat-based inference, and practical user-facing recommendations.

## Completed Projects

| Project | Repository | Description |
|---|---|---|
| Capstone | [Repository](https://github.com/gour6380/SoybeanCropIntelligence) | Builds an end-to-end soybean crop AI and chat inference system. |
| Project 1 | [Repository](https://github.com/gour6380/ai-programming-foundations-project) | Performs exploratory analysis on Alaska mortgage application records. |
| Project 2 | [Repository](https://github.com/gour6380/Home-Advantage-Football-Stats) | Tests and visualizes home-field advantage in football match data. |
| Project 3 | [Repository](https://github.com/gour6380/Breast-Cancer-Wisconsin-ml-Analysis) | Classifies malignant versus benign diagnoses from tumor measurements. |
| Project 4 | [Repository](https://github.com/gour6380/Plant-Disease-CNN-Experiment) | Compares baseline and residual CNNs for plant leaf disease classification. |
| Project 5 | [Repository](https://github.com/gour6380/CVAE-Face-Super-Resolution) | Uses a conditional VAE to reconstruct high-resolution face images. |
| Project 6 | [Repository](https://github.com/gour6380/Agentic-PC-Build-Assistant) | Recommends custom PC builds and parts with cooperating agents. |

### Project Details

#### Capstone: Soybean Crop Intelligence

**High-level goal:** Analyze soybean leaf, canopy, and UAV-style crop images through a staged AI assistant that validates inputs, routes images to expert classifiers, applies super-resolution when useful, retrieves local agronomy context, and returns farmer-facing recommendations.

**Technologies used:** Python 3.13, PyTorch, FastAPI, PydanticAI, Pydantic schemas, ChromaDB, residual CVAE super-resolution, hierarchical image classifiers, Apple Silicon MPS-aware runtime, notebook and web chat interfaces

**Scope:** The repository is organized into `AI_backend`, `AI_agent`, `backend`, `model_training`, `upscale_images`, and `resources`, with shared typed inference logic used by both notebook and FastAPI paths. It supports single-image, multi-image, and folder workflows with suitability gating, leaf/UAV routing, low-resolution upscaling below 512 pixels, local resource retrieval, batch-safe errors, workflow logging, ChromaDB resource indexing, and source-referenced recommendations.

#### Project 1: HMDA 2017 Alaska Mortgage Data Analysis

**High-level goal:** Analyze 2017 Alaska HMDA mortgage records to understand how loan amounts vary with applicant income across loan purposes, loan types, and geographic groups.

**Technologies used:** Python 3.13, Jupyter Notebook, pandas, NumPy, Matplotlib, Seaborn, CFPB HMDA Alaska CSV data, missing-value handling, duplicate removal, correlation analysis

**Scope:** The project loads 12,579 Alaska mortgage records with 78 columns, removes high-missingness columns and duplicates, handles key missing fields, and reduces the analysis dataset to 12,009 rows and 11 columns. It analyzes applicant income, loan amount, loan purpose, loan type, and geography, reporting a moderate 0.53 income-to-loan correlation plus findings around Anchorage concentration, home-purchase amounts, and VA-guaranteed loan sizes.

#### Project 2: Home Field Advantage in European Football

**High-level goal:** Determine whether home-field advantage exists across major European football leagues by testing goal differential and outcome patterns from match data spanning 2012-2025.

**Technologies used:** Python 3.13, Jupyter Notebook, pandas 3.0.0, NumPy 2.4.2, SciPy 1.17.0, Matplotlib, Kaggle Player Scores dataset, t-tests, chi-square test, Cohen’s d, Cramer’s V

**Scope:** The notebook filters 74,028 raw matches down to 51,598 domestic league matches, visualizes goal-differential and match-outcome distributions, and runs one-sample t-tests, chi-square tests, and league-level analyses. The README reports home teams scoring 0.32 more goals per match on average, very small but statistically significant effects, and consistency across the analyzed major leagues.

#### Project 3: Breast Cancer Wisconsin ML Analysis

**High-level goal:** Train and evaluate a logistic-regression classifier that predicts malignant versus benign breast cancer diagnosis from digitized tumor-cell measurements.

**Technologies used:** Python 3.13, scikit-learn 1.8.0, NumPy 2.4.2, pandas 3.0.0, Matplotlib, Seaborn, StandardScaler, Logistic Regression, ROC AUC, confusion matrix, Wisconsin Breast Cancer Diagnostic dataset

**Scope:** The repository uses 569 patient records with 30 numerical features derived from FNA image measurements, covering radius, texture, perimeter, area, smoothness, compactness, concavity, symmetry, and related statistics. The notebook standardizes features, visualizes distributions, trains logistic regression, and reports 96.49% accuracy, 99.60% ROC AUC, precision/recall by class, and confusion-matrix outcomes.

#### Project 4: Plant Disease CNN Experiment

**High-level goal:** Run a controlled PyTorch experiment comparing a baseline CNN against an advanced residual CNN for 38-class PlantVillage leaf disease classification.

**Technologies used:** Python 3.13, PyTorch 2.0+, Apple MPS, PlantVillage color dataset, baseline CNN, residual CNN with GroupNorm skip blocks, AdamW, CosineAnnealingLR, data augmentation, confusion matrices

**Scope:** The project uses 54,305 PlantVillage images split 80/10/10 with fixed hyperparameters so the controlled variable is architecture only. It includes centralized config, dataset loaders, transform utilities, baseline and advanced training entry points, checkpoint/history/metrics artifacts, per-class accuracy comparison, confusion matrices, training curves, and a reported improvement from 43.12% to 99.43% test accuracy.

#### Project 5: CVAE Face Super-Resolution

**High-level goal:** Learn a conditional distribution for reconstructing 512x512 face images from paired 128x128 thumbnails while preserving identity, pose, lighting direction, and broad color structure.

**Technologies used:** Python 3.13, PyTorch, conditional variational autoencoder, FiLM-conditioned decoder, FFHQ-derived paired LR/HR dataset, AdamW, ReduceLROnPlateau, Apple MPS, automated tests

**Scope:** The repository validates 70,000 paired images, creates 56,000/7,000/7,000 train-validation-test manifests with zero cross-split overlap, and trains a 2,278,723-parameter `CVAE_SR` model with L1 plus beta-weighted KL loss. It includes manifest creation, resizing, size checks, training, evaluation, inference scripts, 17 passing preflight tests, saved inference outputs, and responsible-use notes about AI-enhanced face reconstructions.

#### Project 6: Agentic PC Build Assistant

**High-level goal:** Recommend complete custom desktop builds or individual PC parts from a local catalog while handling budgets, missing requirements, compatibility warnings, and non-USD currency requests.

**Technologies used:** Python 3.13, OpenAI-compatible Vocareum endpoint, GPT-4.1 Mini, local CSV PC-part dataset, polars catalog search, two-agent planner/currency architecture, session state, live exchange-rate lookup

**Scope:** The planner agent extracts structured requirements, assembles candidate builds or single-part recommendations from `data/pc_part_dataset/`, validates budget and category coverage, and emits explicit warnings where compatibility checks are partial. The currency agent normalizes non-USD budgets with live reference rates, while the script, notebook, demo mode, architecture diagram, and stored traces show representative end-to-end behavior.

## Certificate

![Certificate](../../certificates/images/capstone-project.png)
