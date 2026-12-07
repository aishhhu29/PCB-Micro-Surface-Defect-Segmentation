# Noise-Robust Adaptive Hybrid Segmentation and Severity Analysis of Micro-Surface Defects in Printed Circuit Boards

## Academic Information

- University: Amrita Vishwa Vidyapeetham
- Course: 21AI639 - Computer Vision and Image Processing
- Assignment: 1

## Project Overview

This project investigates a noise-robust computer vision framework for detecting, segmenting and analysing surface defects in Printed Circuit Boards (PCBs) using classical image processing techniques.

## Objectives

- Noise reduction using linear and nonlinear filters.
- Comparative evaluation of segmentation algorithms.
- Defect extraction using region-based processing.
- Adaptive hybrid segmentation.
- Defect area estimation and severity analysis.

## Dataset

PCB-IND v4 Industrial PCB Surface Defect Dataset.

- Total images: 4,789
- Total annotations: 5,931
- Defect categories: 8
- Annotation format: COCO
- Processing resolution: 128 x 128

Dataset Link: https://doi.org/10.5281/zenodo.19723114

## Methodology

1. Dataset preparation and ROI extraction
2. Gaussian and salt-and-pepper noise simulation
3. Gaussian filtering
4. Median filtering
5. Adaptive hybrid filtering
6. LAB colour transformation and CLAHE
7. K-Means segmentation
8. Mean Shift segmentation
9. Graph-based segmentation
10. Adaptive region growing
11. Connected component analysis
12. Defect extraction and severity estimation

## Innovative Approach

Adaptive Colour-Anomaly Guided Segmentation (ACAGS) integrates background colour modelling, anomaly-guided graph segmentation, constrained region growing and connected component filtering.

A total of 45 parameter configurations were evaluated using 12 calibration images and 20 separate held-out test images.

## Experimental Results

### Noise Reduction

| Filter | PSNR (dB) | SSIM |
|---|---:|---:|
| Noisy Image | 20.9545 | 0.3016 |
| Gaussian | 32.0792 | 0.7956 |
| Median | 34.6191 | 0.8692 |
| Adaptive Hybrid | 31.3302 | 0.7288 |

### Segmentation Performance

Results on 20 controlled simulated stain test images:

| Method | IoU | Dice | Accuracy | Boundary F1 |
|---|---:|---:|---:|---:|
| Graph-Based | 76.80% | 84.30% | 98.46% | 81.39% |
| Original Hybrid | 79.21% | 85.32% | 98.33% | 80.17% |
| ACAGS Final | 59.11% | 71.25% | 97.50% | 56.42% |

## Key Findings

- Median filtering achieved the highest PSNR and SSIM.
- Graph-based segmentation achieved the best boundary accuracy.
- The original hybrid framework achieved the highest IoU and Dice scores.
- ACAGS reduced execution time by approximately 25.91%, but did not improve segmentation accuracy.

## Technologies Used

- Python
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Scikit-image
- SciPy
- Google Colab

## Repository Contents

- Jupyter Notebook: Complete project implementation
- PCB_Final_Results: Initial experimental outputs
- PCB_Optimized_Final: Additional comparative experimental outputs

## How to Run

1. Download the Jupyter notebook.
2. Open the notebook in Google Colab.
3. Download the PCB-IND v4 dataset.
4. Upload the dataset ZIP file.
5. Execute all notebook cells sequentially.

## Limitations

Quantitative segmentation metrics are evaluated using simulated stain masks on real industrial PCB backgrounds. Real PCB segmentation is assessed qualitatively. Severity thresholds are experimental and are not validated industrial standards.

## Conclusion

The project demonstrates the application of classical computer vision techniques to industrial PCB surface inspection and investigates the trade-off between segmentation accuracy, boundary preservation and computational efficiency.
