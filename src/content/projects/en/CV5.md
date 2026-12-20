---
title: Resin Defect Detection | POC
description: A preliminary machine vision feasibility study for industrial air filter products, focusing on material shortage and gate burr detection through image acquisition, imaging condition exploration, and traditional image processing.
image: /images/CV5/cover.jpg
category: ImageProcessing
---

## Project Overview

This project focused on the preliminary technical validation of machine vision-based visual inspection for resin industrial air filter products. The objective was to explore the use of industrial camera images to identify defects occurring during the product molding process.

Two types of air filter products, large and small, were selected as inspection targets. The main focus was on two types of defects: material shortage and gate burrs. The feasibility of machine vision inspection was explored through imaging condition evaluation, image acquisition, and image processing.

I was responsible for the preliminary technical validation, including imaging condition exploration, image acquisition, and defect detection result evaluation, providing technical reference for further development of the inspection solution.

## Inspection Targets & Technical Validation

The validation focused on the following two types of defects:

1. **Material Shortage**

   For the large air filter products, the validation focused on identifying areas of insufficient material formed during the molding process and evaluating whether these defects could be detected in captured images.

2. **Gate Burr**

   For the small air filter products, the validation focused on burrs around the injection molding gate and evaluating the detection capability of machine vision for these features.

A total of 10 samples were used, including both good-quality and defective products, for an initial assessment of the detection approach.

## My Contributions

### 1. Imaging Condition Exploration & Image Acquisition

Explored suitable image acquisition conditions based on different product structures and defect locations.

Key activities included:

- Evaluating camera, lens, and lighting configurations according to product geometry and defect locations.
- Exploring how different camera angles and area lighting conditions affected defect visibility in captured images.
- Acquiring images of both good-quality and defective samples for subsequent algorithm validation.

### 2. Traditional Image Processing-based Defect Detection Validation

Developed image processing programs using C++ and OpenCV to explore defect characteristics and evaluate the feasibility of image-based detection methods.

Key activities included:

- Converting captured images to grayscale and applying binary thresholding to extract target regions.
- Applying contour detection and largest contour extraction to locate the main product region.
- Exploring convex hull analysis and contour difference extraction to identify potential local defect regions.
- Applying morphological operations and contour filtering to refine candidate defect regions.
- Comparing and validating different image processing approaches through parameter adjustment and visualization of intermediate processing results.

### 3. Detection Result Analysis & Technical Documentation

Organized and analyzed validation results obtained under different imaging conditions and image processing methods.

The analysis focused on defect characteristics, product contours, image segmentation results, and candidate region extraction, while examining the applicability and limitations of traditional image processing methods for industrial visual inspection.

## Validation Results

The preliminary technical validation indicated that both types of defects could be detected under the tested imaging conditions using the available samples:

- **Material Shortage:** The material shortage defects on the large air filter samples showed potential for image-based detection.
- **Gate Burr:** The gate burr defects on the small air filter samples also showed potential for machine vision-based detection.

<div class="flex flex-nowrap gap-3 my-6">

  <figure class="flex-1 min-w-0">
    <img
      src="/images/CV5/1.png"
      alt="shortage"
      class="w-full h-32 sm:h-44 object-contain rounded-lg bg-gray-50"
    />
    <figcaption class="text-center text-xs sm:text-sm text-gray-500 mt-2">
      Figure 1. Material Shortage
    </figcaption>
  </figure>

  <figure class="flex-1 min-w-0">
    <img
      src="/images/CV5/2.png"
      alt="shortage"
      class="w-full h-32 sm:h-44 object-contain rounded-lg bg-gray-50"
    />
    <figcaption class="text-center text-xs sm:text-sm text-gray-500 mt-2">
      Figure 2. Material Shortage - result
    </figcaption>
  </figure>
</div>

<div class="flex flex-nowrap gap-3 my-6">
  <figure class="flex-1 min-w-0">
    <img
      src="/images/CV5/3.png"
      alt="burr"
      class="w-full h-32 sm:h-44 object-contain rounded-lg bg-gray-50"
    />
    <figcaption class="text-center text-xs sm:text-sm text-gray-500 mt-2">
      Figure 3. Gate Burr
    </figcaption>
  </figure>

  <figure class="flex-1 min-w-0">
    <img
      src="/images/CV5/4.png"
      alt="burr"
      class="w-full h-32 sm:h-44 object-contain rounded-lg bg-gray-50"
    />
    <figcaption class="text-center text-xs sm:text-sm text-gray-500 mt-2">
      Figure 4. Gate Burr - result
    </figcaption>
  </figure>
</div>

For some products, the detectability of defects could be confirmed under specific camera angles.

This work focused on preliminary feasibility validation. Further evaluation using additional camera angles and a larger number of samples would be required.

## Technologies & Tools

- **Programming Language:** C++
- **Computer Vision Library:** OpenCV
- **Development Environment:** Visual Studio
- **Key Techniques:**
  - Industrial Visual Inspection
  - Image-based Defect Detection
  - Grayscale Conversion & Thresholding
  - Contour Detection & Analysis
  - Convex Hull Analysis
  - Morphological Operations
  - Contour-based Region Filtering
  - Image Processing Visualization

## Project Summary

Through this POC, I took the lead in the preliminary work, covering product image acquisition, imaging condition exploration, and image processing algorithm validation.

For material shortage and gate burr defects, I used C++ and OpenCV to experiment with different image processing methods and adjusted parameters based on intermediate results. The validation confirmed the feasibility of detecting both defect types using the available samples under certain imaging conditions.

This project gave me a more practical understanding of the preliminary validation process for industrial machine vision inspection, as well as hands-on experience in applying traditional image processing techniques to real-world product defect detection.
