# Image Preprocessing for OCR Enhancement on Noisy Scanned Documents

## Overview

This project presents an image preprocessing pipeline designed to improve Optical Character Recognition (OCR) performance on noisy scanned documents. The proposed pipeline enhances document readability and improves text extraction accuracy by applying several image enhancement techniques before OCR processing.

## Objectives

- Improve the readability of noisy scanned documents.
- Enhance OCR confidence scores.
- Increase the number of detected words.
- Evaluate the impact of preprocessing on image quality.
- Compare OCR performance before and after preprocessing.

## Dataset

The project was evaluated using noisy scanned document images containing various document types.

## Preprocessing Pipeline

The preprocessing pipeline consists of the following steps:

### 1. Grayscale Conversion

Convert RGB images to grayscale to reduce computational complexity while preserving textual information.

### 2. Image Resizing

Increase image resolution using bicubic interpolation to improve the visibility of small characters.

### 3. Contrast Enhancement

Apply Contrast Limited Adaptive Histogram Equalization (CLAHE) to improve local contrast and make faded text more visible.

### 4. Noise Reduction

Apply median filtering to remove noise while preserving text edges.

## OCR Evaluation

OCR performance is evaluated before and after preprocessing using Tesseract OCR.

### Evaluation Metrics

- OCR Confidence Score
- Detected Word Count
- Processing Time

## Image Quality Evaluation

Image quality is evaluated using the following metrics:

### PSNR

Peak Signal-to-Noise Ratio (PSNR) measures the similarity between the original and processed image.

### SSIM

Structural Similarity Index (SSIM) evaluates how well the processed image preserves the original document structure.


## Results

The preprocessing pipeline improves document readability and OCR performance by enhancing text visibility and reducing image noise. Performance is assessed using OCR confidence, detected word count, PSNR, SSIM, and processing time.
