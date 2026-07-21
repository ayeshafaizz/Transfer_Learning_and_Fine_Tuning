# Transfer Learning with MobileNetV2 on Flowers Dataset

## Overview

This project demonstrates transfer learning and fine-tuning using MobileNetV2 for flower image classification. A pretrained MobileNetV2 model with ImageNet weights is used as the feature extractor and then fine-tuned to improve classification performance on a custom flowers dataset.

## Objectives

* Load and preprocess a flower image dataset.
* Apply transfer learning using MobileNetV2.
* Train a classifier with frozen pretrained layers.
* Fine-tune the last layers of the model.
* Compare performance before and after fine-tuning.
* Visualize training and validation accuracy.

## Dataset

Flowers Recognition Dataset (5 Classes):

* Daisy
* Dandelion
* Rose
* Sunflower
* Tulip

## Technologies Used

* Python
* TensorFlow / Keras
* MobileNetV2
* NumPy
* Matplotlib

## Project Workflow

1. Load and preprocess flower images.
2. Split data into training and validation sets.
3. Load MobileNetV2 with ImageNet weights.
4. Freeze the pretrained layers.
5. Train the classification head.
6. Unfreeze the last 30 layers.
7. Fine-tune the model with a lower learning rate.
8. Compare validation accuracy before and after fine-tuning.
9. Save the trained model.

## Results

The fine-tuned MobileNetV2 model achieved improved validation accuracy compared to the frozen-feature-extractor model, demonstrating the effectiveness of transfer learning and selective fine-tuning.
