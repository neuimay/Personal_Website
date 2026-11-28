---
title: 工业轴类零部件外观检测｜POC 技术验证
description: 面向工业轴类零部件的外观检测需求，从工业相机拍摄条件验证入手，探索规则式图像处理与 AI 缺陷检测方案。针对铸造气孔和表面划伤等缺陷，开展图像采集、区域处理、模型训练及检测结果评估，分析不同技术方案在工业视觉检测中的可行性与局限。
image: /images/CV3/cover.jpg
category: ImageProcessing
---

## 项目概述

本项目是面向工业轴类零部件外观检测需求开展的前期技术验证（Proof of Concept, POC），旨在评估通过计算机视觉技术自动检测产品表面缺陷的可行性。

项目从工业相机拍摄测试开始，针对不同拍摄环境与曝光条件进行图像采集，随后分别探索传统规则式图像处理和 AI 缺陷检测方法。

主要检测目标包括铸造气孔（Cast Porosity）和表面划伤（Surface Scratches）。通过图像预处理、检测区域划分、图像组合、AI 模型训练及测试结果分析，对比不同技术方案的检测表现。

本项目停留在前期 POC 阶段，主要成果为成像方案及缺陷检测技术的初步验证，未进入正式项目开发与生产部署。

## 项目背景与目标

针对客户提供的轴类零部件样品，开展铸造气孔和表面划伤的外观检测可行性验证。

由于产品表面存在不同纹理及成像条件差异，需要先确认合适的拍摄环境，再评估图像处理算法能否从产品背景中提取目标缺陷。

主要目标：

- 探索适用于轴类零部件的工业视觉拍摄环境。
- 验证不同曝光条件对缺陷成像效果的影响。
- 探索规则式图像处理对铸造气孔和划伤的检测能力。
- 尝试通过 AI 模型识别不同类型的表面缺陷。
- 分析误检情况，评估现有方案的技术局限。

## 技术方案与验证过程

### 1. 工业视觉成像验证

首先，针对客户提供的轴类零部件（Shaft）样品开展拍摄测试。

由于产品整体长度较长，无法通过单次拍摄完整覆盖，因此将产品划分为 5 个部位，依次进行分段拍摄，采集各部位的表面图像数据，为后续缺陷可检测性分析提供数据基础。

每种拍摄环境分别使用两种曝光条件：

- 曝光条件 300：以铸造气孔和划伤检测为目标。
- 曝光条件 500：以划伤检测为目标。

通过对比不同拍摄环境及曝光条件下的图像，初步确认目标缺陷的成像效果，为后续图像处理提供输入数据。

本次拍摄验证使用 1 个产品样品，其中包含缺陷。

### 2. 规则式图像处理

针对不同检测区域，探索基于传统图像处理规则的缺陷提取方法。

在其中一项处理方案中，将图像划分为三个区域（Crop1、Crop2、Crop3），根据各区域的图像特征分别生成处理结果，再通过图像叠加形成组合图像。

<figure class="my-6">
  <img
    src="/images/CV3/1.jpg"
    alt="Crop Region Explanation"
    class="w-full rounded-lg"
  />
  <figcaption class="text-center text-sm text-gray-500 mt-2">
    图 1. 原始图像及三个检测区域（Crop1、Crop2、Crop3）划分示意
  </figcaption>
</figure>

具体流程：

- 将原始图像划分为不同检测区域。
- 根据区域特征调整缺陷与背景的明暗表现。
- 分别生成各区域的处理图像。
- 对处理结果进行组合与叠加。
- 分析目标缺陷是否能够从背景纹理中有效提取。

初步结果表明，部分目标缺陷能够通过图像处理得到响应，但产品表面污渍、纹理及其他非缺陷特征也可能被识别，造成过检测（False Positive）。

<figure class="my-6">
  <img
    src="/images/CV3/3.jpg"
    alt="Detection Example"
    class="w-full rounded-lg"
  />
  <figcaption class="text-center text-sm text-gray-500 mt-2">
    图 2. 基于图像处理与叠加的缺陷提取示例
  </figcaption>
</figure>

### 3. AI 缺陷检测

使用 [Roxy AI](https://roxy-ai.jp/) 平台开展 AI 缺陷检测模型的训练与验证。

<div class="flex flex-nowrap gap-3 my-6">

  <figure class="flex-1 min-w-0">
    <img
      src="/images/CV3/chusu_1.bmp"
      alt="铸造气孔缺陷样本 1"
      class="w-full h-32 sm:h-44 object-contain rounded-lg bg-gray-50"
    />
    <figcaption class="text-center text-xs sm:text-sm text-gray-500 mt-2">
      图 1. 铸造气孔（NG）样本 1
    </figcaption>
  </figure>

  <figure class="flex-1 min-w-0">
    <img
      src="/images/CV3/chusu_2.bmp"
      alt="铸造气孔缺陷样本 2"
      class="w-full h-32 sm:h-44 object-contain rounded-lg bg-gray-50"
    />
    <figcaption class="text-center text-xs sm:text-sm text-gray-500 mt-2">
      图 2. 铸造气孔（NG）样本 2
    </figcaption>
  </figure>
</div>

<div class="flex flex-nowrap gap-3 my-6">
  <figure class="flex-1 min-w-0">
    <img
      src="/images/CV3/kizu_1.bmp"
      alt="表面划伤缺陷样本 1"
      class="w-full h-32 sm:h-44 object-contain rounded-lg bg-gray-50"
    />
    <figcaption class="text-center text-xs sm:text-sm text-gray-500 mt-2">
      图 3. 表面划伤（NG）样本 1
    </figcaption>
  </figure>

  <figure class="flex-1 min-w-0">
    <img
      src="/images/CV3/kizu_2.bmp"
      alt="表面划伤缺陷样本 2"
      class="w-full h-32 sm:h-44 object-contain rounded-lg bg-gray-50"
    />
    <figcaption class="text-center text-xs sm:text-sm text-gray-500 mt-2">
      图 4. 表面划伤（NG）样本 2
    </figcaption>
  </figure>
</div>

本次验证设置了正常品（OK）及两类不良标签：

- OK：正常图像
- kizu：划伤类缺陷
- chusu：铸造气孔类缺陷

模型采用 MobileNetV3Large，通过图像分割生成训练数据，并对模型进行训练、阈值调整及测试。

**训练数据**

| 数据类别       | 原始图像数量 |
| -------------- | -----------: |
| 正常图像（OK） |           29 |
| 不良图像       |           17 |

AI 验证报告记录的分割图像数量：

| 标签  | 分割图像数量 |
| ----- | -----------: |
| OK    |        2,226 |
| kizu  |        2,040 |
| chusu |          680 |

通过模型测试，观察 AI 对不同缺陷类别的识别效果，并与规则式图像处理结果进行比较。

## POC 验证结果

### 1. 成像与缺陷可检测性

根据前期拍摄验证报告，在本次提供的样品上：

- 铸造气孔：初步确认具有检测可能性。
- 表面划伤：初步确认具有检测可能性。

上述结论仅针对本次样品及拍摄条件，不代表已经完成批量产品或生产环境验证。

### 2. 规则式图像处理

规则式图像处理能够对部分目标缺陷产生响应，但在多个检测案例中出现过检测。

尤其是产品表面污渍及类似划伤的纹理特征，可能被算法识别为缺陷，需要进一步改善处理规则与判断条件。

### 3. AI 模型测试

根据 Roxy AI 验证报告，本次测试集包含 23 张图像，其中正常图像 14 张、不良图像 9 张。

| 评价指标           | 测试结果 |
| ------------------ | -------: |
| 正确率（Accuracy） |   91.30% |
| 再现率（Recall）   |  100.00% |
| 过检测率           |    8.70% |
| 检测漏检           |     0 张 |
| 过检测             |     2 张 |

本次测试中，模型检测出了全部 9 张不良图像，但有 2 张正常图像被误判为不良。

平均单张图像判定时间约为 40 ms，为报告记录的模型判定时间，不代表完整检测系统的处理周期。

### 4. 误检问题与技术局限

在检测结果分析中，发现部分被识别为划伤的区域实际上并非明确的划伤，而是外观上与划伤相似的区域。

此外，产品表面污渍也可能造成过检测。

从本次验证结果来看：

- 规则式图像处理对表面纹理和处理参数较为敏感。
- AI 检测在本次测试中表现优于规则式处理，但仍存在过检测。
- 部分疑似缺陷需要结合实际产品质量标准进一步确认。
- 当前样品数量及测试范围有限，仍需要更多样本验证检测稳定性。

## 项目总结与后续方向

本次 POC 从工业相机拍摄环境验证开始，逐步开展规则式图像处理与 AI 缺陷检测实验，初步确认了铸造气孔和表面划伤在特定样品上的视觉检测可能性。

通过对比两种检测方案，进一步了解了工业视觉检测中成像条件、产品表面特征、训练样本以及缺陷判定标准对检测效果的影响。

后续方向包括：

- 继续研究基于 AI 的缺陷检测方法。
- 增加不同状态的产品样本，改善模型训练与验证的代表性。
- 针对表面污渍及疑似划伤引起的误检进行进一步分析。
- 与客户确认边界缺陷的质量判定标准。

本项目最终停留在前期技术验证阶段，尚且未进入正式受注后的完整开发、现场调试及生产部署。

## 技术实践与经验积累

通过本次项目，积累了传统图像处理与 AI 缺陷检测方面的实践经验：

- **传统图像处理：** 实践了图像区域裁剪、分区域处理、图像组合与叠加，以及视频帧提取和多帧图像组合等方法。
- **AI 模型训练：** 使用 Roxy AI 平台，接触了训练数据准备、缺陷分类、图像分割、数据优化、模型训练及测试评估等流程。
- **检测结果分析：** 通过测试结果分析误检原因，进一步理解成像条件、图像特征及训练数据质量对检测效果的影响。

通过本次实践，初步建立了从工业图像采集、传统图像处理到 AI 模型训练与检测结果评估的技术认知。

## 技术栈

- **AI Inspection:** Roxy AI
- **Deep Learning Model:** MobileNetV3Large
- **Computer Vision:** Rule-based Image Processing
- **Image Processing:** Image Cropping, Region-based Processing, Image Combination
- **Imaging:** Industrial Camera, Lens, Bar Lighting, Exposure Control
