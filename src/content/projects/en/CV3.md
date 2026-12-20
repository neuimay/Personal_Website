---
title: Shaft Surface Inspection | POC
description: A proof-of-concept study exploring machine vision inspection for industrial shaft components. The project covers industrial imaging validation, rule-based image processing, and AI-based defect detection for cast porosity and surface scratches, including image acquisition, region-based processing, model training, and evaluation of detection performance and technical limitations.
image: /images/CV3/cover.jpg
category: ImageProcessing
---

## Project Overview

This project was an early-stage Proof of Concept (POC) study aimed at evaluating the feasibility of automated surface defect inspection for industrial shaft components using computer vision techniques.

The work began with industrial camera imaging tests under different lighting and exposure conditions, followed by explorations of two approaches: traditional rule-based image processing and AI-based defect detection.

The primary inspection targets were cast porosity and surface scratches. The study involved image preprocessing, inspection region segmentation, image combination, AI model training, and test result analysis to evaluate the performance of different inspection approaches.

The project remained at the preliminary POC stage. Its main outcomes were the initial validation of imaging conditions and defect detection methods, without proceeding to formal development or production deployment.

## Project Background & Objectives

The objective was to evaluate the feasibility of visually inspecting cast porosity and surface scratches on shaft samples provided by a customer.

Due to variations in surface textures and imaging conditions, suitable imaging setups first needed to be identified. The study then explored whether image processing algorithms could extract target defects from the product's background features.

Key objectives:

- Explore suitable industrial imaging setups for shaft inspection.
- Evaluate the effects of different exposure conditions on defect visibility.
- Investigate the detection capabilities of rule-based image processing for cast porosity and surface scratches.
- Experiment with AI models for identifying different types of surface defects.
- Analyze false positives and evaluate the technical limitations of the proposed approaches.

## Technical Approach & Validation Process

### 1. Industrial Vision Imaging Validation

Imaging tests were conducted on shaft samples provided by the customer.

Due to the overall length of the product, a single capture could not cover the entire shaft. Therefore, the product was divided into five sections, which were photographed sequentially to collect image data for subsequent defect detectability analysis.

Two exposure settings were used for each imaging setup:

- Exposure setting 300: Targeted at cast porosity and surface scratches.
- Exposure setting 500: Targeted at surface scratches.

Images captured under different imaging setups and exposure conditions were compared to evaluate the visibility of the target defects and provide input data for subsequent image processing.

The imaging validation was conducted using one product sample containing defects.

### 2. Rule-based Image Processing

Traditional rule-based image processing methods were explored to extract defects from different inspection regions.

In one processing approach, the image was divided into three regions (Crop1, Crop2, and Crop3). Each region was processed separately according to its image characteristics, and the resulting images were then combined through image overlay.

<figure class="my-6">
  <img
    src="/images/CV3/1.jpg"
    alt="Illustration of image cropping regions"
    class="w-full rounded-lg"
  />
  <figcaption class="text-center text-sm text-gray-500 mt-2">
    Figure 1. Original Image and Division into Three Inspection Regions (Crop1, Crop2, and Crop3)
  </figcaption>
</figure>

The processing workflow included:

- Dividing the original image into multiple inspection regions.
- Adjusting the contrast between defects and background features based on regional characteristics.
- Generating processed images for each region.
- Combining and overlaying the individual processing results.
- Evaluating whether target defects could be effectively extracted from background textures.

Initial results showed that some target defects produced detectable responses through image processing. However, surface stains, textures, and other non-defect features could also be detected, resulting in false positives.

<figure class="my-6">
  <img
    src="/images/CV3/3.jpg"
    alt="Defect extraction example"
    class="w-full rounded-lg"
  />
  <figcaption class="text-center text-sm text-gray-500 mt-2">
    Figure 2. Example of Defect Extraction Using Combined Image Processing
  </figcaption>
</figure>

### 3. AI-based Defect Detection

The [Roxy AI](https://roxy-ai.jp/) platform was used to train and validate AI-based defect detection models.

<div class="flex flex-nowrap gap-3 my-6">

  <figure class="flex-1 min-w-0">
    <img
      src="/images/CV3/chusu_1.bmp"
      alt="Casting blowhole defect sample 1"
      class="w-full h-32 sm:h-44 object-contain rounded-lg bg-gray-50"
    />
    <figcaption class="text-center text-xs sm:text-sm text-gray-500 mt-2">
      Fig. 1. Casting Blowhole (NG) – Sample 1
    </figcaption>
  </figure>

  <figure class="flex-1 min-w-0">
    <img
      src="/images/CV3/chusu_2.bmp"
      alt="Casting blowhole defect sample 2"
      class="w-full h-32 sm:h-44 object-contain rounded-lg bg-gray-50"
    />
    <figcaption class="text-center text-xs sm:text-sm text-gray-500 mt-2">
      Fig. 2. Casting Blowhole (NG) – Sample 2
    </figcaption>
  </figure>
</div>

<div class="flex flex-nowrap gap-3 my-6">
  <figure class="flex-1 min-w-0">
    <img
      src="/images/CV3/kizu_1.bmp"
      alt="Surface scratch defect sample 1"
      class="w-full h-32 sm:h-44 object-contain rounded-lg bg-gray-50"
    />
    <figcaption class="text-center text-xs sm:text-sm text-gray-500 mt-2">
      Fig. 3. Surface Scratch (NG) – Sample 1
    </figcaption>
  </figure>

  <figure class="flex-1 min-w-0">
    <img
      src="/images/CV3/kizu_2.bmp"
      alt="Surface scratch defect sample 2"
      class="w-full h-32 sm:h-44 object-contain rounded-lg bg-gray-50"
    />
    <figcaption class="text-center text-xs sm:text-sm text-gray-500 mt-2">
      Fig. 4. Surface Scratch (NG) – Sample 2
    </figcaption>
  </figure>
</div>

Three image classes were defined for this validation:

- OK: Normal product images
- kizu: Surface scratches
- chusu: Cast porosity

The model used MobileNetV3Large. Image segmentation was applied to generate training data, followed by model training, threshold adjustment, and testing.

**Training Data**

| Data Category      | Number of Original Images |
| ------------------ | ------------------------: |
| Normal Images (OK) |                        29 |
| Defect Images      |                        17 |

The number of segmented images recorded in the AI validation report:

| Label | Number of Segmented Images |
| ----- | -------------------------: |
| OK    |                      2,226 |
| kizu  |                      2,040 |
| chusu |                        680 |

Model testing was conducted to observe the recognition performance across different defect categories and compare the results with those obtained through rule-based image processing.

## POC Validation Results

### 1. Imaging and Defect Detectability

According to the preliminary imaging validation report, the following results were obtained from the provided sample:

- Cast porosity: Initial feasibility of detection was confirmed.
- Surface scratches: Initial feasibility of detection was confirmed.

These findings apply only to the tested sample and imaging conditions. They do not represent validation across mass-produced products or actual production environments.

### 2. Rule-based Image Processing

Rule-based image processing produced responses to some target defects, but false positives were observed in multiple inspection cases.

In particular, surface stains and textures resembling scratches could be incorrectly identified as defects. Further refinement of processing rules and decision criteria would therefore be necessary.

### 3. AI Model Evaluation

According to the Roxy AI validation report, the test dataset contained 23 images, including 14 normal images and 9 defective images.

| Evaluation Metric   | Test Result |
| ------------------- | ----------: |
| Accuracy            |      91.30% |
| Recall              |     100.00% |
| False Positive Rate |       8.70% |
| Missed Defects      |           0 |
| False Positives     |           2 |

The model successfully detected all 9 defective images. However, 2 normal images were incorrectly classified as defective.

The average inference time was approximately 40 ms per image, as recorded in the report. This represents model inference time rather than the processing cycle time of a complete inspection system.

### 4. False Positives and Technical Limitations

Analysis of the detection results revealed that some regions identified as scratches were not confirmed defects, but rather surface features with appearances similar to scratches.

Surface stains also contributed to false positives.

Key observations from this validation included:

- Rule-based image processing was sensitive to surface textures and processing parameters.
- AI-based detection performed better than rule-based processing in this test, but false positives remained.
- Some ambiguous defect-like features required further clarification based on actual product quality standards.
- The limited number of samples and test coverage meant that additional validation was necessary to assess detection stability.

## Project Summary & Future Directions

This POC started with industrial camera imaging validation and progressed to experiments with rule-based image processing and AI-based defect detection. The study provided initial evidence that cast porosity and surface scratches could be visually detected under specific sample and imaging conditions.

By comparing the two inspection approaches, the project provided practical insights into how imaging conditions, product surface characteristics, training data, and defect classification criteria affect industrial vision inspection performance.

Potential future directions include:

- Further exploration of AI-based defect detection methods.
- Expanding the product sample dataset to improve the representativeness of model training and validation.
- Further investigating false positives caused by surface stains and scratch-like textures.
- Clarifying defect classification criteria for borderline cases with the customer.

The project remained at the preliminary technical validation stage and did not proceed to formal commissioned development, on-site commissioning, or production deployment.

## Technical Experience & Practical Learning

Through this project, I gained practical experience in traditional image processing and AI-based defect detection:

- **Traditional Image Processing:** Practiced image cropping, region-based processing, image combination and overlay, as well as video frame extraction and multi-frame image composition.
- **AI Model Training:** Used the Roxy AI platform and gained experience with training data preparation, defect classification, image segmentation, dataset optimization, model training, and evaluation.
- **Detection Result Analysis:** Analyzed false positives and developed a better understanding of how imaging conditions, image characteristics, and training data quality affect detection performance.

This project provided an initial understanding of the workflow from industrial image acquisition and traditional image processing to AI model training and defect detection evaluation.

## Tech Stack

- **AI Inspection:** Roxy AI
- **Deep Learning Model:** MobileNetV3Large
- **Computer Vision:** Rule-based Image Processing
- **Image Processing:** Image Cropping, Region-based Processing, Image Combination
- **Imaging:** Industrial Camera, Lens, Bar Lighting, Exposure Control
