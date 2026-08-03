# Brain Tumor Detection using Deep Learning

Brain Tumor Detection project using Deep Learning and Computer Vision to classify brain MRI images.

## Description

This project detects and classifies brain tumors from MRI images using Transfer Learning with EfficientNetB0. The model leverages a pre-trained EfficientNetB0 backbone for feature extraction, followed by custom classification layers to accurately classify brain MRI scans into four categories. The project demonstrates the application of deep learning and computer vision in medical image analysis.

## Features

- Brain tumor detection from MRI images.
- Brain tumor classification from MRI images.
- Transfer Learning using EfficientNetB0.
- Image preprocessing and augmentation.
- Multi-class classification (4 classes).
- High-performance feature extraction using a pre-trained model.
- Easy to extend with additional medical datasets.

## Technologies Used

- Python
- TensorFlow / Keras
- EfficientNetB0
- OpenCV
- NumPy
- Matplotlib
- Jupyter Notebook

## Dataset

- Dataset: https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset/data?utm_source=chatgpt.com

## Model

- EfficientNetB0 (Transfer Learning)
- Global Average Pooling
- Custom Conv2D Layer
- Dense Softmax Output Layer (4 Classes)


## Libraries
tensorflow
opencv-python
numpy
matplotlib
scikit-learn
jupyter
```

## Results

The trained model successfully classifies MRI images into tumor and non-tumor categories, demonstrating the potential of deep learning in medical image analysis.

## Future Improvements

- Improve model accuracy.
- Train on larger medical datasets.
- Deploy the model as a web application.
- Add tumor localization and segmentation.

