# Natural Language Processing

## Course Summary

This course was completed as part of the Master’s Degree in Artificial Intelligence program. The linked projects cover sequence and language modeling tasks, including part-of-speech tagging with a Brown corpus workflow, English-to-French neural machine translation, and CTC-based automatic speech recognition. The repositories demonstrate corpus preparation, recurrent model comparison, acoustic feature extraction, sequence decoding, and evaluation of NLP and speech pipelines.

## Completed Projects

| Project | Repository | Description |
|---|---|---|
| Project 1 | [Repository](https://github.com/gour6380/HiddenMarkovPOSTagger) | Builds baseline and HMM workflows for part-of-speech tagging. |
| Project 2 | [Repository](https://github.com/gour6380/EnglishFrenchMachineTranslation) | Compares recurrent neural architectures for translation. |
| Project 3 | [Repository](https://github.com/gour6380/CTCSpeechRecognizer) | Builds and compares CTC acoustic models for speech recognition. |

### Project Details

#### Project 1: Hidden Markov POS Tagger

**High-level goal:** Explore part-of-speech tagging on the Brown corpus with the universal tagset by building a Most Frequent Class baseline and working through an HMM-style tagging workflow.

**Technologies used:** Python, Jupyter Notebook, Brown corpus, universal tagset, Most Frequent Class baseline, Hidden Markov Model assignment workflow, helper utilities

**Scope:** The repository is documented as a course project snapshot with corpus inspection, train/test preparation, per-word baseline tag lookup, HMM notebook sections, and supporting helper files. The README notes that verified saved outputs are strongest for the MFC baseline while the HMM portion is preserved as part of the assignment workflow.

#### Project 2: English-French Machine Translation

**High-level goal:** Translate short English sentences into French by preprocessing aligned sentence pairs and comparing several recurrent neural architectures in one notebook.

**Technologies used:** Python, TensorFlow, Keras, Jupyter Notebook, NumPy, tokenization, sequence padding, GRU, embeddings, bidirectional recurrent layers, encoder-decoder model, Udacity small English-French corpus

**Scope:** The repository loads `small_vocab_en` and `small_vocab_fr` with 137,860 aligned lines, tokenizes and pads integer sequences, trains simple GRU, embedding, bidirectional, encoder-decoder, and final hybrid models, and decodes predicted French text. The README records validation metrics for each architecture, with the final hybrid model reaching 0.9360 validation accuracy and producing sample translations.

#### Project 3: CTC Speech Recognizer

**High-level goal:** Convert raw WAV audio into text by comparing CTC-based acoustic models and training a convolutional plus bidirectional GRU speech-recognition pipeline.

**Technologies used:** Python, Keras, Jupyter Notebook, CTC loss, spectrogram features, MFCC features, convolutional layers, bidirectional GRU, LibriSpeech-style audio manifests

**Scope:** The notebook converts WAV files into normalized acoustic features, trains and compares several CTC acoustic-model variants, and focuses on experimentation rather than a packaged ASR product. Supporting modules handle feature extraction and model definitions while `vui_notebook.ipynb` records the end-to-end speech-to-text workflow.

## Certificate

![Certificate](../../certificates/images/natural-language-processing.png)
