# Apple Defect Detection

An image-based project focused on identifying potential defects in apples using Python and image processing techniques.

## Project Overview

This project uses OpenCV to analyse apple images and identify potential defect regions through image segmentation and contour detection.

## Tools & Technologies
- Python
- OpenCV
- NumPy
- Matplotlib
- K-Means Clustering

## Techniques Used
- Image Preprocessing
- HSV Color Segmentation
- K-Means Clustering
- Image Thresholding
- Contour Detection

## Project Workflow
1. Load apple images.
2. Convert images into HSV color space.
3. Apply K-Means clustering for color segmentation.
4. Use thresholding to extract potential defect regions.
5. Detect and highlight contours.
6. Visualize the processed images.

## Dataset
- 11 apple images.
- Image directory: `Data/img/`

## Project Notebook

[View Apple Defect Detection Notebook](./apple%20defect.ipynb)

Open the notebook using Jupyter Notebook to explore the Python code and image processing results.

## Key Learning Outcomes
- Image processing using OpenCV.
- Image segmentation using K-Means clustering.
- Color-based defect identification.
- Contour detection and visualization.

## How to Run

**Install the required libraries:**

```bash
pip install opencv-python numpy matplotlib
```

**Run the notebook:**

Open `apple defect.ipynb` using Jupyter Notebook or Google Colab.

## Project Details
- **Domain:** Computer Vision
- **Programming Language:** Python
- **Project:** Apple Defect Detection
