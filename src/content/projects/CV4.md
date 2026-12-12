---
title: 工业精密轴类零件尺寸测量｜相机标定
description: 面向工业精密轴类零件的尺寸测量需求，参与公司内部机器视觉技术验证。通过棋盘格标定板采集多角度图像，使用 C++ 与 OpenCV 实现相机标定、相机参数计算及图像畸变校正，了解视觉测量流程中相机标定对尺寸测量精度的影响。
image: /images/CV4/cover.png
category: ImageProcessing
---

## 项目概述

本项目是针对公司内部工业产品开展的一项视觉测量技术验证，主要研究如何通过工业相机采集的图像，对精密轴类金属零件的加工尺寸进行测量。

项目以轴类零件的直径尺寸为主要测量对象，围绕图像采集、相机标定、图像处理及尺寸测量等环节，探索机器视觉技术在工业尺寸检测场景中的应用。

我参与了项目中的部分技术验证工作，主要负责相机标定相关实验与程序实现，并对整体视觉测量方法进行了学习和内部技术整理。

## 测量方法概述

整体视觉测量流程主要包括以下几个环节：

1. **相机标定（Camera Calibration）**

   使用棋盘格标定板采集不同角度下的图像，通过角点检测与相机标定计算，估计相机内参及镜头畸变参数，为后续图像校正提供基础。

2. **图像畸变校正（Image Undistortion）**

   根据标定得到的相机参数，对原始图像进行畸变校正，观察校正前后的图像变化，降低镜头畸变对后续尺寸测量的影响。

3. **参考线与特征提取（Reference Line & Feature Extraction）**

   在整体测量流程中，通过图像处理方法提取参考线及零件边缘等特征，为后续尺寸计算提供图像坐标依据。

4. **尺寸换算与测量（Dimensional Measurement）**

   结合图像中的像素距离与实际物理尺寸之间的比例关系，将像素坐标转换为实际尺寸，用于轴类零件直径等加工尺寸的测量。

## 我的工作内容

### 1. 相机标定实验

使用黑白棋盘格标定板进行相机标定实验，通过从不同角度采集多张标定图像，获取用于相机参数计算的图像数据。

主要工作包括：

- 准备棋盘格标定图案，并采集不同角度下的标定图像。
- 使用 C++ 与 OpenCV 编写相机标定程序。
- 通过棋盘格角点检测（Chessboard Corner Detection）识别标定图像中的特征点。
- 使用亚像素角点优化（Sub-pixel Corner Refinement）提高角点定位精度。
- 根据多张标定图像计算相机内参矩阵及镜头畸变系数。

<div class="flex flex-nowrap gap-3 my-6">
  <img src="/images/CV4/calibration-01.png" alt="Calibration image 1" />
  <img src="/images/CV4/calibration-02.png" alt="Calibration image 2" />
  <img src="/images/CV4/calibration-03.png" alt="Calibration image 3" />
  <img src="/images/CV4/calibration-04.png" alt="Calibration image 4" />
</div>

### 2. 图像畸变校正

在完成相机参数计算后，进一步应用标定结果进行图像畸变校正。

主要工作包括：

- 根据相机内参和畸变系数生成优化后的相机矩阵。
- 使用 OpenCV 对原始图像进行畸变校正（Image Undistortion）。
- 对比校正前后的图像，观察镜头畸变的修正效果。
- 了解相机标定与图像校正对后续视觉尺寸测量的作用。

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

### 3. 测量方法学习与技术整理

在参与相机标定工作的同时，了解项目整体的视觉尺寸测量方法，并对相关技术流程进行整理。

重点关注相机标定、图像特征提取、像素与实际尺寸换算之间的关系，以及这些环节对工业尺寸测量可靠性的影响。

## 技术与工具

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

## 项目总结

通过本次内部技术验证，进一步了解了工业视觉测量中相机标定与图像校正的基本原理及实现方式，并积累了使用 C++ 和 OpenCV 进行相机标定实验的实践经验。

这项工作也让我认识到，在基于图像的工业尺寸测量中，图像采集质量、相机参数及图像校正等前置环节，会直接影响后续特征提取与尺寸计算的可靠性。
