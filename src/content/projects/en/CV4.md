---
title: Shaft Measurement | Camera Calibration
description: Participated in an internal machine vision study for dimensional measurement of precision industrial shafts. Captured multi-angle images using a chessboard calibration pattern and implemented camera calibration, intrinsic parameter estimation, and image undistortion using C++ and OpenCV. Explored the impact of camera calibration on the accuracy of vision-based dimensional measurement.
image: /images/CV4/cover.png
category: ImageProcessing
---

## Project Overview

This project was an internal technical study focused on applying machine vision to dimensional measurement of precision industrial components. The objective was to explore how images captured by an industrial camera could be used to measure machining dimensions of precision metal shafts.

With shaft diameter as the primary measurement target, the study covered several stages of the vision measurement process, including image acquisition, camera calibration, image processing, and dimensional measurement.

I participated in selected technical validation tasks, primarily focusing on camera calibration experiments and program implementation, while also studying and documenting the overall vision-based measurement workflow.

## Measurement Methodology

The overall vision measurement workflow consisted of the following stages:

1. **Camera Calibration**

   Images were captured from multiple angles using a chessboard calibration pattern. Through corner detection and camera calibration, the camera intrinsic parameters and lens distortion coefficients were estimated to provide the foundation for subsequent image correction.

2. **Image Undistortion**

   The estimated camera parameters were applied to correct lens distortion in the original images. The corrected results were compared with the original images to understand how distortion correction helps reduce the impact of lens distortion on subsequent dimensional measurements.

3. **Reference Line & Feature Extraction**

   Image processing techniques were used within the overall measurement workflow to extract reference lines and component edges, providing image-coordinate information for subsequent dimensional calculations.

4. **Dimensional Conversion & Measurement**

   The relationship between pixel distances and actual physical dimensions was used to convert image coordinates into real-world measurements, supporting the measurement of shaft diameters and other machining dimensions.

## My Contributions

### 1. Camera Calibration Experiments

Conducted camera calibration experiments using a black-and-white chessboard pattern. Images were captured from multiple angles to obtain the data required for camera parameter estimation.

Key tasks included:

- Preparing the chessboard calibration pattern and capturing calibration images from multiple angles.
- Developing a camera calibration program using C++ and OpenCV.
- Detecting feature points in calibration images through chessboard corner detection.
- Applying sub-pixel corner refinement to improve corner localization accuracy.
- Calculating the camera intrinsic matrix and lens distortion coefficients from multiple calibration images.

<div class="flex flex-nowrap gap-3 my-6">
  <img src="/images/CV4/calibration-01.png" alt="Calibration image 1" />
  <img src="/images/CV4/calibration-02.png" alt="Calibration image 2" />
  <img src="/images/CV4/calibration-03.png" alt="Calibration image 3" />
  <img src="/images/CV4/calibration-04.png" alt="Calibration image 4" />
</div>

### 2. Image Undistortion

After calculating the camera parameters, the calibration results were applied to perform image undistortion.

Key tasks included:

- Generating an optimized camera matrix based on the intrinsic parameters and distortion coefficients.
- Applying OpenCV image undistortion to the original images.
- Comparing images before and after correction to observe the effects of lens distortion removal.
- Understanding the role of camera calibration and image correction in subsequent vision-based dimensional measurement.

<div class="my-6">
  <img
    src="/images/CV4/undistortion.gif"
    alt="Camera undistortion and coordinate origin transformation"
    class="w-full rounded-lg"
    loading="lazy"
  />
  <p class="text-sm text-center text-gray-500 mt-2">
    Camera undistortion and coordinate origin transformation
  </p>
</div>

### 3. Measurement Methodology Study & Technical Documentation

Alongside the camera calibration work, I studied the overall vision-based dimensional measurement methodology and documented the relevant technical workflow.

The main focus was understanding the relationships between camera calibration, image feature extraction, and pixel-to-physical dimension conversion, as well as how these stages affect the reliability of industrial dimensional measurement.

## Technologies & Tools

- **Programming Language:** C++
- **Computer Vision Library:** OpenCV
- **Development Environment:** Visual Studio
- **Key Techniques:**
  - Camera Calibration
  - Chessboard Corner Detection
  - Sub-pixel Corner Refinement
  - Lens Distortion Correction
  - Image Undistortion
  - Image-based Dimensional Measurement

## Project Summary

Through this internal technical study, I gained practical experience in camera calibration experiments and image undistortion using C++ and OpenCV, while developing a better understanding of the fundamental principles behind industrial vision-based measurement.

This work also highlighted the importance of image acquisition quality, camera parameters, and image correction in vision-based dimensional measurement. These preliminary stages directly influence the reliability of subsequent feature extraction and dimensional calculations.
