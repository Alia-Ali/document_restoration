# Document Restoration for OCR



## Overview



This project presents a document image preprocessing pipeline designed to improve Optical Character Recognition (OCR) performance on scanned documents. The pipeline enhances image quality through a sequence of preprocessing techniques before text extraction.



## Objectives



- Improve OCR confidence scores.

- Increase the number of detected words.

- Enhance document readability.

- Evaluate image quality after preprocessing.



## Dataset



The project was tested on scanned document datasets containing noisy and low-quality document images.



## Methodology



The preprocessing pipeline consists of:



1. Grayscale Conversion

2. Image Resizing using Bicubic Interpolation

3. Contrast Enhancement using CLAHE

4. Noise Reduction using Median Filtering



## Evaluation Metrics



The performance of the pipeline is evaluated using:



- OCR Confidence Score

- Detected Word Count

- PSNR (Peak Signal-to-Noise Ratio)

- SSIM (Structural Similarity Index)

- Processing Time



## Technologies Used



- Python

- OpenCV

- NumPy

- Pandas

- Tesseract OCR

- Matplotlib









## Results



The preprocessing pipeline improves text visibility and OCR performance while maintaining document structure and processing efficiency.
