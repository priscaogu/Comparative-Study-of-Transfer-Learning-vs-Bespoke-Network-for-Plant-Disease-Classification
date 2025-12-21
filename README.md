# Comparative-Study-of-Transfer-Learning-vs-Bespoke-Network-for-Plant-Disease-Classification
VGG16 vs Custom CNN

# Project Contributions

This project was completed collaboratively, with responsibilities divided across team members while maintaining shared oversight and review of all stages. All members contributed to the final poster content, interpretation of results, and proofreading.

## Chidimma
Dataset Handling & Transfer Learning (VGG16)

Imported and organised the Plant Disease Classification dataset from Kaggle.

Performed data cleaning and verification, ensuring correct class labels (Healthy, Powdery, Rust) and directory structure.

Conducted exploratory data analysis (EDA), including class distribution across training, validation, and test splits.

Implemented transfer learning using VGG16, including:

Image resizing to 224 × 224 pixels to meet VGG16 input requirements.

Model-specific ImageNet preprocessing using preprocess_input.

Freezing pretrained convolutional layers.

Adding and training custom classification layers.

Trained, validated, and tested the VGG16 model.

Recorded performance metrics, including accuracy, loss, validation loss, inference cost, model size, Class-wise recall, macro F1-score and misclassification patterns.


## Ruvimbo
Preprocessing & Custom CNN Development

Designed and implemented the image preprocessing pipeline, including:

Image resizing to 224 × 224 pixels.

Pixel-value normalisation to the [0,1] range for the bespoke CNN.

Use of Keras ImageDataGenerators for efficient loading and batching.

Developed a bespoke Convolutional Neural Network from scratch, consisting of:

Multiple convolutional and pooling layers for feature extraction.

Dropout for regularisation.

Fully connected layers for classification.

Trained, validated, and tested the custom CNN.

Evaluated performance using:

Accuracy and loss curves.

Class-wise recall and macro F1-score.

Confusion matrix analysis to identify main misclassifications.

Measured training time and inference cost for comparison with VGG16.

## Gopal
Model Comparison & Poster Design

Led the comparative analysis between VGG16 (transfer learning) and the custom CNN, focusing on:

Classification performance.

Model size and number of parameters.

Training efficiency and inference cost.

Strengths and limitations of each approach.

Interpreted results in the context of real-world deployment trade-offs (accuracy vs efficiency).

Structured the conference poster, ensuring:

Clear side-by-side architectural comparison.

Concise presentation of key results.

Readability at poster distance.

Coordinated visual layout, tables, and figures to align with academic poster standards.

## Shared Contributions

Joint interpretation of experimental results.

Agreement on evaluation metrics (accuracy, macro F1-score, recall, confusion matrix).

Poster content refinement, proofreading, and formatting.

Preparation of GitHub repository for reproducibility and transparency.
