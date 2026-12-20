---
title: 工业空气滤清器缺陷检测｜POC 技术验证
description: 面向工业空气滤清器产品的外观缺陷检测需求，参与公司内部机器视觉可行性验证。针对成型欠肉与浇口毛刺缺陷，开展样品图像采集、成像条件探索及图像处理结果确认，验证机器视觉技术在工业产品缺陷检测场景中的应用可能性。
image: /images/CV5/cover.jpg
category: ImageProcessing
---

## 项目概述

本项目针对工业空气滤清器树脂产品的外观缺陷检测需求，开展机器视觉检测的前期技术验证，主要研究通过工业相机采集的图像识别产品成型过程中产生的缺陷。

项目以空气滤清器大小两类产品为检测对象，重点关注成型欠肉（材料缺失）及浇口毛刺等缺陷。围绕产品成像条件、图像采集及图像处理等环节，探索机器视觉技术在工业外观检测中的应用可行性。

我负责了项目的前期技术验证工作，主要涉及成像条件探索、图像采集及缺陷检测效果确认，为后续检测方案的进一步完善提供技术参考。

## 检测对象与技术验证内容

本次验证主要针对以下两类缺陷：

1. **成型欠肉（Material Shortage）**

   针对大型空气滤清器产品，观察产品成型过程中局部材料不足所形成的外观缺陷，并验证其在图像中的可识别性。

2. **浇口毛刺（Gate Burr）**

   针对小型空气滤清器产品，观察注塑浇口附近产生的毛刺特征，并验证机器视觉对相关缺陷的检测能力。

本次验证共使用 10 个样品，包括良品及不同缺陷样品，用于初步确认检测方法的可行性。

## 我的工作内容

### 1. 成像条件探索与图像采集

针对不同产品结构及缺陷位置，探索适合机器视觉检测的图像采集条件。

主要工作包括：

- 根据产品结构及缺陷位置，研究相机、镜头与照明方式的配置。
- 探索不同拍摄方向及面光源照明条件对缺陷成像效果的影响。
- 采集良品与缺陷样品的图像，为后续算法验证提供数据。

### 2. 基于传统图像处理的缺陷检测算法验证

使用 C++ 与 OpenCV 编写图像处理程序，针对产品图像中的缺陷特征开展算法探索与检测可行性验证。

主要工作包括：

- 对采集图像进行灰度化与阈值二值化处理，提取目标区域。
- 使用轮廓检测与最大轮廓提取方法，定位产品主体区域。
- 通过凸包分析及轮廓差异提取，探索产品局部缺陷区域的识别方法。
- 使用形态学处理及轮廓筛选方法，优化候选缺陷区域的提取效果。
- 通过参数调整及中间处理结果可视化，对不同图像处理方法进行比较与验证。

### 3. 检测结果分析与技术整理

对不同成像条件及图像处理方法下的验证结果进行整理与分析。

重点关注缺陷特征、产品主体轮廓、图像分割效果及候选区域提取之间的关系，了解传统图像处理方法在工业外观缺陷检测中的适用性与局限性。

## 验证结果

本次前期技术验证结果表明，在所提供的样品及已验证的成像条件下：

- **成型欠肉：** 大型空气滤清器样品中的欠肉缺陷具备图像检测可行性。
- **浇口毛刺：** 小型空气滤清器样品中的浇口毛刺缺陷具备图像检测可行性。

<div class="flex flex-nowrap gap-3 my-6">

  <figure class="flex-1 min-w-0">
    <img
      src="/images/CV5/1.png"
      alt="shortage"
      class="w-full h-32 sm:h-44 object-contain rounded-lg bg-gray-50"
    />
    <figcaption class="text-center text-xs sm:text-sm text-gray-500 mt-2">
      图 1. 成型欠肉
    </figcaption>
  </figure>

  <figure class="flex-1 min-w-0">
    <img
      src="/images/CV5/2.png"
      alt="shortage"
      class="w-full h-32 sm:h-44 object-contain rounded-lg bg-gray-50"
    />
    <figcaption class="text-center text-xs sm:text-sm text-gray-500 mt-2">
      图 2. 成型欠肉-解析结果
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
      图 3. 浇口毛刺
    </figcaption>
  </figure>

  <figure class="flex-1 min-w-0">
    <img
      src="/images/CV5/4.png"
      alt="burr"
      class="w-full h-32 sm:h-44 object-contain rounded-lg bg-gray-50"
    />
    <figcaption class="text-center text-xs sm:text-sm text-gray-500 mt-2">
      图 4. 浇口毛刺-解析结果
    </figcaption>
  </figure>
</div>

对于部分产品，在特定拍摄方向下即可确认缺陷的可检测性。

本次工作主要完成初步可行性验证，后续仍需针对其他拍摄方向及更多样品开展进一步的处理与确认。

## 技术与工具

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

## 项目总结

通过本次 POC 验证，我实际主导了从产品图像采集、成像条件探索到图像处理算法验证的前期工作。

针对成型欠肉和浇口毛刺两类缺陷，我使用 C++ 与 OpenCV 尝试了不同的图像处理方法，并根据中间处理结果调整参数，确认了现有样品及部分拍摄条件下的缺陷检测可行性。

这次项目让我对工业产品视觉检测的前期验证流程有了更具体的认识，也积累了将传统图像处理方法应用于实际产品缺陷检测的经验。
