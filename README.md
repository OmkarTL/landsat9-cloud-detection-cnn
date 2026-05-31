# Hybrid Cloud Detection and Segmentation using Landsat-9 Multispectral Imagery

## Overview

This project presents a hybrid cloud detection framework for multispectral satellite imagery using spectral thresholding and Convolutional Neural Network (CNN)-based segmentation techniques. The system was developed using Landsat-9 Level-2 satellite imagery and implemented in Python using TensorFlow, Rasterio, and NumPy.

The project combines traditional spectral analysis with deep learning-based segmentation to improve cloud-region detection and spatial cloud-mask representation in remote sensing workflows.

---

## Features

* Spectral threshold-based cloud detection
* CNN-based cloud segmentation using a lightweight U-Net inspired architecture
* Red, NIR, Thermal, and QA_PIXEL band analysis
* IoU-based segmentation evaluation
* Multispectral satellite image preprocessing
* Visualization of cloud masks and segmentation outputs

---

## Dataset

The project uses:

* Landsat-9 Level-2 Surface Reflectance Dataset
* QA_PIXEL cloud mask reference layer
* Multispectral bands:

  * Red Band (SR_B4)
  * Near Infrared Band (SR_B5)
  * Thermal Infrared Band (ST_B10)

Dataset Source:

* USGS Landsat Archive

---

## Methodology

### 1. Spectral Thresholding

Cloud regions are initially detected using:

* Red-band reflectance
* Red–NIR spectral difference
* Thermal threshold analysis

### 2. CNN Segmentation

A lightweight U-Net inspired CNN model is trained using:

* Multispectral satellite inputs
* QA_PIXEL cloud-mask labels

### 3. Evaluation

Performance is evaluated using:

* Intersection over Union (IoU)
* Visual cloud-mask comparison

---

## Experimental Results

| Method                | IoU Score |
| --------------------- | --------- |
| Spectral Thresholding | 0.1649    |
| CNN Segmentation      | 0.4762    |

The CNN-based segmentation approach demonstrated significantly improved cloud-region representation and spatial overlap compared to traditional thresholding methods.

---

## Technologies Used

* Python
* TensorFlow / Keras
* Rasterio
* NumPy
* OpenCV
* Matplotlib
* Scikit-learn
* Jupyter Notebook

---

## Repository Structure

```text
landsat9-cloud-detection-cnn
│
├── paper
├── notebook
├── figures
├── results
├── README.md
├── LICENSE
└── requirements.txt
```

---

## Research Paper

The complete research paper is available in the `paper/` directory.

Title:
**Hybrid Cloud Detection in Multispectral Satellite Imagery using Spectral Thresholding and CNN Segmentation**

---

## Applications

* Remote sensing preprocessing
* Weather monitoring
* Environmental surveillance
* Agricultural analysis
* Satellite image enhancement
* Atmospheric studies

---

# Dataset Download Information

## Dataset Source

The satellite imagery used in this project was obtained from the United States Geological Survey (USGS) Landsat Collection archive.

Official Source:
https://earthexplorer.usgs.gov/scene/metadata/full/5e83d14f2fc39685/LC90050532026149LGN00

---

## Required Landsat-9 Bands

The following Level-2 Surface Reflectance bands were used in this project:

| Band         | Description             | File Name    |
| ------------ | ----------------------- | ------------ |
| Red Band     | Surface Reflectance Red | SR_B4.TIF    |
| NIR Band     | Near Infrared           | SR_B5.TIF    |
| Thermal Band | Surface Temperature     | ST_B10.TIF   |
| QA Mask      | Cloud Mask Reference    | QA_PIXEL.TIF |

---

## Dataset Type

* Landsat-9 Level-2 Surface Reflectance Data
* Collection 2
* GeoTIFF (.TIF) format

---

## Recommended File Naming

Rename the downloaded files for easier implementation:

| Original Name       | Recommended Name |
| ------------------- | ---------------- |
| LC09_*_SR_B4.TIF    | red.TIF          |
| LC09_*_SR_B5.TIF    | nir.TIF          |
| LC09_*_ST_B10.TIF   | thermal.TIF      |
| LC09_*_QA_PIXEL.TIF | qa_pixel.TIF     |

---

## Notes

* Large raw satellite files are not included in this repository due to GitHub storage limitations.
* Users can download the required datasets directly from the USGS EarthExplorer portal.
* Ensure all bands belong to the same Landsat scene for proper alignment and preprocessing.


## Future Improvements

* Training on larger satellite datasets
* Advanced segmentation architectures
* Real-time cloud detection pipelines
* Improved thin-cloud segmentation
* Multi-sensor satellite integration

---

## Author

**Lakshmi Omkareswar Thummagunta**
Department of Electronics and Communication Engineering
SCSVMV University, India

## Co-Author

**Venkatesh Peruboina**
Department of Electronics and Communication Engineering
SCSVMV University, India

---