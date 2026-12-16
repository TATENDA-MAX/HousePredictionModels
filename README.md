# Multi-Modal House Price Prediction

![Python](https://img.shields.io/badge/Python-3-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![Domain](https://img.shields.io/badge/Domain-Real%20Estate-green)

A framework for predicting house prices in Zimbabwe from **property photos and listing data together**. It is set up to compare 21 Convolutional Neural Network (CNN) architectures as the image backbone.

## Architecture

The model has two branches:

1. **Visual branch (CNN):** extracts features from a photo of the property.
2. **Tabular branch (dense layer):** processes the listing details.
3. **Fusion:** joins both outputs and passes them through dense layers that predict the price.

```mermaid
graph LR
    A[Property photo] --> B[CNN backbone]
    C[Listing data] --> D[Dense layer]
    B --> E[Concatenate]
    D --> E
    E --> F[Dense layers]
    F --> G[Predicted price]
```

## Models

| Status | Architectures |
|---|---|
| Own branch in the code, some simplified (13) | AlexNet, NiN, VGG, ResNet, Inception-V3, Inception-ResNet-v2, Xception, DenseNet, MobileNet-V2, Squeeze-and-Excitation, Highway, WideResNet, CapsuleNet |
| Placeholder, currently runs a basic CNN (8) | ZfNet, GoogleNet, Inception-V4, FractalNet, Residual Attention, Competitive Squeeze and Excitation, HRNetV2, ResNeXt |

## Dataset

Property listings from Zimbabwe. The dataset is not included in this repository.

- **Images:** property photos (the first photo of each listing is used)
- **Numeric features:** bedrooms, bathrooms, land area, building area
- **Categorical features:** location, property type
- **Target:** listing price in USD

## Getting started

```bash
git clone https://github.com/TATENDA-MAX/HousePredictionModels.git
cd HousePredictionModels
pip install -r requirements.txt
jupyter notebook HousePredictionModel.ipynb
```

Set `IMAGE_DIR` and `CSV_FILE` in the configuration cell, and the path in the `read_csv` cell below it, to your own data. The notebook was written in Google Colab, where a GPU is recommended.

## Status

Each model is scored by validation mean absolute error (MAE). The saved run stops during the first model (AlexNet, epoch 6 of 10), so there are no comparison results yet.
