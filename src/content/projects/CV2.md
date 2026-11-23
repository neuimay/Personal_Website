---
title: 大学联合研究｜工业外观缺陷检测
description: 与企业合作开展工业外观缺陷检测研究，面向汽车工具制造场景，探索基于计算机视觉的产品表面缺陷自动检测方法。通过图像采集方案设计、图像预处理及传统图像处理算法开发，研究表面变色、渗出痕迹与污渍等缺陷的识别与检测，并评估相关方法在工业视觉检测中的应用可行性。
image: /images/CV2/wrench.png
category: ImageProcessing
---

## 1. 项目基本信息

| 项目属性     | 内容                                          |
| ------------ | --------------------------------------------- |
| 项目名称     | 汽车轮胎拆装工具表面缺陷检测                  |
| 项目时间     | 2025年1月 – 2025年5月                         |
| 大学研究时间 | 2025年3月 – 2025年5月                         |
| 项目性质     | 客户委托研发项目                              |
| 研究机构     | 中部大学（Chubu University）                  |
| 研究方向     | Industrial Computer Vision / Image Processing |
| 开发环境     | Visual Studio Code, OpenCV                    |
| 项目角色     | 独立负责项目研究、算法设计及程序开发          |

**项目背景：**

本项目为一家汽车工具制造企业委托的工业视觉研发项目，研究对象为汽车轮胎拆装过程中使用的 Wheel Wrench（轮胎扳手）。

项目于2025年1月开始准备，前期在公司内完成拍摄方案设计及图像数据采集。2025年3月至5月，作为公司与中部大学合作研究安排的一部分，在大学教授的研究室开展集中研究与技术验证。

## 2. 项目目标（Project Objectives）

研究开发一种基于图像处理的自动化外观缺陷检测方法，用于识别 Wheel Wrench 产品表面可能出现的以下异常：

- 变色（Discoloration）
- 渗出痕迹（Staining / Residue）
- 污渍（Contamination）

主要研究目标：

1. 设计适合产品外观检测的图像采集方案，研究相机及照明条件对图像质量的影响。
2. 通过图像预处理和数据分割，提取稳定的产品检测区域。
3. 研究传统图像处理算法，实现产品表面异常区域的自动检测。
4. 通过实验与结果分析，评估不同算法的检测效果及适用条件。
5. 分析误检问题及现有算法的局限性，探索后续优化方向。

## 3. 技术方案与研究流程（Technical Approach）

### 3.1 图像采集方案设计（Image Acquisition Planning）

在前往中部大学研究之前，负责设计产品图像采集方案。

主要工作：

- 规划产品拍摄方式及图像采集流程。
- 考虑相机、照明条件及产品摆放等成像因素。
- 收集产品不同状态下的图像样本。
- 整理 NG / OK 图像数据，为后续算法研究准备实验数据集。

其中，NG 图像包含需要检测的异常样本，OK 图像用于正常产品状态的分析和比较。

### 3.2 数据分割（Data Segmentation）

对原始产品图像进行区域分割，将检测对象划分为左侧和右侧区域，分别进行后续图像处理。

研究过程中探索了不同于传统固定 Mask 的区域提取方式，结合亮度直方图分析及同步加算（Synchronous Addition）等方法，提高检测区域提取对位置偏移的适应能力。

### 3.3 图像预处理（Image Preprocessing）

对分割后的图像区域分别进行预处理。

主要处理步骤：

- Normalization：图像正规化。
- Brightness Correction：亮度补正。
- Morphological Processing：形态学处理。

通过预处理改善图像质量，为后续噪声去除及异常区域提取提供相对稳定的输入。

### 3.4 噪声去除（Noise Reduction）

研究并比较不同图像降噪方法的效果。

主要研究方法：

- Non-Local Means (NLM)
- Median Blur

通过实验分析不同降噪方法对产品表面细节、噪声及潜在缺陷特征的影响，理解不同算法的原理、效果及适用条件。

### 3.5 缺陷候选区域提取（Defect Candidate Extraction）

在降噪处理后，通过阈值处理及区域标记等方法提取异常候选区域。

主要处理步骤：

1. Thresholding：阈值处理。
2. Labeling：区域标记及候选区域提取。

通过分析图像中的异常亮度及区域特征，探索表面缺陷的自动检测方法。

### 3.6 频域分析（Frequency Domain Analysis）

除空间域图像处理外，还研究了基于傅里叶变换（Fourier Transform）的频域分析方法。

通过分析图像中的高频与低频成分，学习不同频率成分的含义及其与产品表面缺陷特征之间的关系。

## 4. 个人职责（My Contributions）

独立负责本项目的研究与开发工作，涵盖从前期图像数据准备到算法实验及结果分析的完整过程。

主要职责：

**Image Acquisition & Dataset Preparation**

- 设计产品图像采集方案。
- 规划拍摄条件并收集 NG / OK 图像样本。
- 整理实验所需的图像数据。

**Image Processing Algorithm Development**

- 设计图像处理流程。
- 使用 OpenCV 编写图像处理程序。
- 实现及测试图像预处理、区域分割、降噪和候选区域提取等处理方法。

**Experimental Analysis & Optimization**

- 通过实验比较不同图像处理方法的效果。
- 分析缺陷检测结果及误检情况。
- 根据实验结果持续调整算法参数和处理流程。
- 探索不同产品表面特征对检测效果的影响。

**Research Reporting**

- 整理研究过程及实验结果。
- 制作最终研究汇报 PPT。
- 汇报项目进展、技术问题及研究结论。

## 5. 技术课程与专题实践（Technical Study & Practical Exercises）

在中部大学研究期间，除了开展工业产品表面缺陷检测研究，还参与了教授安排的四个技术领域的专题学习。每个领域均包含理论知识讲解及教授布置的实践习题（Exercises），通过理论学习与实际操作相结合，拓展了在数字信号处理、图像处理及人工智能领域的技术知识。

### 5.1 Digital Filters（数字滤波）

学习数字滤波器的基本原理、设计方法及其在信号处理中的应用。

主要学习内容与实践：

- 数字滤波器的基本原理及工作机制。
- Low-pass Filter（低通滤波器）的设计与应用。
- High-pass Filter（高通滤波器）的设计与应用。
- 滤波器特性及参数变化对信号处理结果的影响。
- 通过实践习题理解不同滤波器的设计思路及应用场景。

### 5.2 Image Processing（图像处理）

学习数字图像处理的基本理论及常见算法，通过实践习题理解图像处理技术的应用。

主要学习内容与实践：

- Image Filtering（图像滤波）。
- Edge Detection（边缘检测）。
- Fourier Transform（傅里叶变换）。
- 图像空间域与频域分析。
- 不同图像处理方法的原理及处理效果比较。

通过相关练习，进一步理解图像滤波、边缘特征提取及频域分析等技术，并将部分知识应用于 Wheel Wrench 表面缺陷检测研究。

### 5.3 Audio Processing（音频信号处理）

接触图像处理以外的数字音频信号处理技术，拓展对数字信号处理领域的认识。

主要学习内容与实践：

- Audio Signal Processing（音频信号处理）。
- Waveform Analysis（音频波形分析）。
- Frequency Spectrum Analysis（频谱分析）。
- Audio Filtering（音频滤波）。
- Noise Reduction（音频降噪）。

通过音频文件处理及相关实践练习，学习从时域和频域角度分析音频信号，并理解滤波及降噪技术在音频处理中的应用。

### 5.4 Neural Networks & AI（神经网络与人工智能）

学习人工神经网络及人工智能领域的基础理论，了解数据驱动的智能信息处理方法。

主要学习内容：

- Artificial Neural Networks（人工神经网络）的基本概念。
- Neural Network Architecture（神经网络结构）。
- Neural Network Training（神经网络训练原理）。
- 神经网络的基本工作机制。
- 人工智能技术在信息处理领域的应用。

通过教授的理论讲解及相关习题，初步理解神经网络的基本结构、学习机制及训练原理，建立对机器学习与深度学习相关技术的基础认识。

本阶段以理论学习和基础练习为主，未独立开发或训练神经网络模型。

### 5.5 Learning Outcomes（学习成果）

通过三个多月的专题学习及实践练习，系统接触了四个相互关联的技术领域：

- **Digital Signal Processing:** 学习低通及高通滤波器的设计原理，理解数字滤波技术。
- **Image Processing:** 实践图像滤波、边缘检测及傅里叶变换等图像处理方法。
- **Audio Processing:** 通过音频文件、波形、频谱及降噪练习，了解数字音频信号处理技术。
- **Neural Networks & AI:** 理解人工神经网络的基本结构、工作机制及训练原理。

这些学习经历拓展了对不同类型数字信号及智能信息处理技术的理解，也为后续深入学习计算机视觉、机器学习及人工智能相关技术奠定了理论基础。

## 6. 大学合作研究与技术讨论（Academic Collaboration）

研究期间，每周与中部大学教授进行两次定期 Discussion。

**Technical Lectures**

教授围绕以下四个领域开展技术讲解：

1. Digital Filters（数字滤波）
2. Image Processing（图像处理）
3. Audio Processing（音声处理）
4. Neural Networks & AI（神经网络与人工智能）

**Research Progress Discussions**

定期汇报当前项目的研究进展、实验结果及遇到的技术问题。

教授根据研究情况提出问题、分析建议，并指导下一阶段的研究方向。

通过课程学习与实际项目研究相结合，进一步理解图像处理及相关技术的理论基础与应用方法。

## 7. 研究成果（Research Outcomes）

通过本次研究，取得了以下阶段性成果：

### 7.1 柔性数据分割方法的学习与应用

探索了基于亮度直方图分析、同步加算等方法的检测区域提取方式。

相比传统固定 Mask 提取方式，进一步理解了如何提高区域分割方法对产品位置偏移的适应能力。

### 7.2 深化对图像降噪方法的理解

通过实际实验，深入理解了 Non-Local Means (NLM) 等代表性降噪算法的原理、处理效果及适用条件。

通过不同方法的比较，分析降噪处理对产品表面细节及异常区域检测的影响。

### 7.3 掌握空间域与频域分析的基础知识

在空间域图像处理之外，进一步研究了基于 Fourier Transform 的频域分析方法。

初步理解了高频、低频成分的含义，以及不同频率成分与产品表面特征之间的关系。

### 7.4 初步验证表面缺陷检测的可行性

基于研究期间收集的图像数据，初步验证了对产品表面变色、渗出痕迹及污渍进行自动检测的可行性。

但在不同产品及表面条件下，仍存在一定程度的误检问题，需要进一步优化。

## 8. 技术挑战与局限性（Challenges & Limitations）

### 8.1 产品表面反射差异导致的过检

不同产品之间存在表面反射率及表面加工状态的差异。

在当前图像处理参数下，部分产品中能够检测到反射较弱的缺陷，但在其他产品上可能因表面反射差异而产生噪声误检。

因此，单一参数配置难以完全适应不同产品的表面特征。

### 8.2 产品原有表面纹理导致的过检

部分产品表面本身存在制造过程中形成的纹理或图案。

这些纹理在不同产品之间的位置及形状具有随机性，容易被现有图像处理算法误判为缺陷。

由于其分布缺乏固定规律，仅依靠传统规则式图像处理方法较难有效区分产品原有纹理与实际缺陷。

### 8.3 检测区域覆盖范围有限

研究期间主要针对部分产品区域（箇所A）开展算法开发及实验验证。

其他区域仍需要进一步分析，以确认不同区域的成像特征及检测方法是否适用。

## 9. 后续研究计划（Future Work）

研究结束时，原计划返回公司后继续推进以下工作：

1. **Imaging Environment Re-evaluation**
   - 调查实际生产或检测环境中的相机及照明条件。
   - 根据新的拍摄环境重新采集图像样本。
   - 根据实际成像条件调整图像预处理及检测算法。

2. **False Positive Reduction**
   - 继续研究抑制噪声误检的方法。
   - 优化现有图像处理参数及检测流程。

3. **Machine Learning Integration**
   - 探索引入机器学习方法。
   - 研究区分产品原有表面纹理与实际缺陷的可能性。

4. **Expansion of Inspection Coverage**
   - 继续研究箇所A以外的其他产品区域。
   - 探索适用于不同区域的图像处理及缺陷检测方法。

**项目后续情况：**

上述内容属于当时制定的后续研究计划。由于之后公司安排了其他项目，本项目未继续推进，因此这些计划并未全部实施或完成。

## 10. 技术栈（Technologies & Methods）

**Development Environment**

- Visual Studio Code
- C++ / OpenCV

**Image Processing**

- Data Segmentation
- Image Normalization
- Brightness Correction
- Morphological Operations
- Non-Local Means (NLM)
- Median Filtering
- Thresholding
- Connected Component Labeling

**Image Analysis**

- Histogram Analysis
- Fourier Transform
- Spatial Domain Analysis
- Frequency Domain Analysis

**Research & Evaluation**

- Image Dataset Preparation
- NG / OK Image Comparison
- Experimental Analysis
- Detection Result Evaluation
- Algorithm Parameter Optimization

---

## 11. 项目总结（Project Summary）

本项目是一次以实际工业产品为对象的计算机视觉研发实践。

从前期成像方案设计、图像数据采集，到图像预处理、传统图像处理算法开发及实验分析，独立参与并负责了项目的主要技术工作。

通过在中部大学研究室的集中研究，不仅加深了对数字滤波、图像处理及频域分析等技术的理解，也进一步认识到传统规则式图像处理方法在复杂工业表面检测场景中的适用范围与局限性。

本次研究为后续工业外观检测、计算机视觉及 AI 驱动的工程自动化相关工作积累了实践经验。
