# CLIP for Zero-Shot Waste Classification ♻️

## Project Overview

This academic project explores the capabilities of **CLIP (Contrastive Language–Image Pre-training)** for zero-shot waste classification using the TrashNet dataset.

The objective is to understand, implement, and evaluate vision-language models for a practical GreenTech application without additional model training.

## Dataset

We use the [TrashNet dataset](https://github.com/garythung/trashnet), containing 2,527 waste images distributed across six categories:

- Cardboard
- Glass
- Metal
- Paper
- Plastic
- Trash

A balanced subset of 300 images (50 per class) is selected for experimentation.

## Methodology

- Image preprocessing and dataset exploration.
- Image and text embedding extraction using CLIP ViT-B/32.
- Cosine similarity and Softmax-based classification.
- Implementation of symmetric contrastive loss.
- Zero-shot classification and prompt comparison.
- Performance evaluation using Top-1 and Top-5 accuracy.
- Robustness evaluation under image perturbations.

## Team Contributions

### Malak Azzouz — CLIP Implementation and Mathematical Foundations

- Dataset exploration, preprocessing and balanced sampling.
- Integration of the pre-trained CLIP model.
- Image and text embedding extraction.
- Implementation of cosine similarity and zero-shot classification.
- Study and implementation of contrastive loss.
- Analysis of prediction scores and class probabilities.
- Interpretation of the mathematical foundations of CLIP.

### Malek Lahbib — Performance Evaluation and Robustness

- Evaluation of classification performance.
- Comparison of different text prompts.
- Calculation of Top-1 and Top-5 accuracy.
- Robustness experiments using image blur and noise.
- Analysis and visualization of experimental results.
- Identification of model limitations and misclassifications.

## Technologies

- Python
- PyTorch
- OpenAI CLIP
- NumPy
- Pandas
- Matplotlib
- Pillow
- Google Colab

## Learning Objectives

- Understand multimodal representation learning.
- Explore contrastive learning and embedding spaces.
- Evaluate zero-shot classification performance.
- Investigate prompt engineering and model robustness.

## References

- [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020)
- [OpenAI CLIP](https://github.com/openai/CLIP)
- [TrashNet Dataset](https://github.com/garythung/trashnet)

## Academic Context

Vision-Language Models Project — Third-year Business Computing, 2026–2027.
