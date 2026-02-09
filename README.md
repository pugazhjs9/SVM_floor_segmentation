# Floor vs Non-Floor Segmentation using SVM

A machine learning project that implements and compares three different Support Vector Machine (SVM) approaches for floor segmentation in images.

## Overview

This project explores pixel-level and region-based segmentation techniques to distinguish floor regions from non-floor regions in indoor images. It provides a comprehensive comparison of different feature engineering approaches for SVM-based image segmentation.

## Approaches Implemented

### Approach 1: Pixel-based SVM with RGB Features
- Uses raw RGB color values as features for each pixel
- Simple and fast baseline approach
- Classifies each pixel independently based on its color

### Approach 2: Pixel-based SVM with RGB + Spatial Features
- Extends Approach 1 by adding normalized (x, y) coordinates
- Incorporates spatial information about pixel location
- Helps capture the fact that floors are typically at the bottom of images

### Approach 3: Region-based Classification using SLIC + SVM
- Uses SLIC (Simple Linear Iterative Clustering) for superpixel segmentation
- Extracts mean RGB features from each superpixel
- Classifies superpixels instead of individual pixels
- More robust to noise and provides smoother segmentation

## Project Structure

```
floor_vs_nonfloor_svm_project/
├── README.md
├── floor_segmentation_svm.ipynb    # Main Jupyter notebook with all implementations
└── dataset/
    ├── training_set/
    │   ├── *.jpg                    # Training images
    │   └── label_training_dataset.json  # COCO format annotations
    └── testing_set/                 # Test images
```

## Requirements

- Python 3.x
- NumPy
- Matplotlib
- Pillow (PIL)
- OpenCV (cv2)
- scikit-learn
- scikit-image

## Installation

```bash
pip install numpy matplotlib pillow opencv-python scikit-learn scikit-image
```

## Usage

1. Open the Jupyter notebook:
   ```bash
   jupyter notebook floor_segmentation_svm.ipynb
   ```

2. Run all cells sequentially to:
   - Load and preprocess the training images
   - Train SVM models for each approach
   - Evaluate performance metrics
   - Visualize segmentation results

## Dataset Format

The project uses COCO format annotations with polygon segmentation masks for floor regions. Training images are loaded from the `dataset/training_set/` directory along with their corresponding annotations in `label_training_dataset.json`.

## Evaluation Metrics

Each approach is evaluated using:
- **Accuracy**: Overall pixel-wise classification accuracy
- **Precision**: Ratio of correctly predicted floor pixels
- **Recall**: Ratio of actual floor pixels correctly identified
- **Training Time**: Time to train the model
- **Inference Time**: Time to segment a new image

## Features

- COCO format annotation support
- Automatic mask generation from polygon annotations
- Image resizing for consistent processing (256x256)
- Visualization of training data and segmentation results
- Comparative analysis of all three approaches

## Results

The notebook provides visual comparisons of:
- Training images with their ground truth masks
- Predicted segmentation masks from each approach
- Performance metrics comparison across approaches

## License

This project is for educational purposes.

## Acknowledgments

- scikit-learn for SVM implementation
- scikit-image for SLIC superpixel segmentation
- COCO annotation format for standardized labeling
