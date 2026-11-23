---
title: University Collaborative
description: An industrial computer vision research project conducted in collaboration with a manufacturing company, focusing on automated surface defect detection for automotive tools. The research involved imaging setup design, image preprocessing, and traditional image processing algorithm development to investigate the detection of surface discoloration, residue marks, and contamination, and evaluate the feasibility of these methods for industrial visual inspection.
image: /images/CV2/wrench.png
category: ImageProcessing
---

## 1. Project Overview

| Project Attribute          | Details                                                                           |
| -------------------------- | --------------------------------------------------------------------------------- |
| Project Name               | Surface Defect Detection for Automotive Wheel Wrenches                            |
| Project Period             | January 2025 – May 2025                                                           |
| University Research Period | March 2025 – May 2025                                                             |
| Project Type               | Client-Commissioned R&D Project                                                   |
| Research Institution       | Chubu University, Japan                                                           |
| Research Field             | Industrial Computer Vision / Image Processing                                     |
| Development Environment    | Visual Studio Code, OpenCV                                                        |
| Role                       | Independently responsible for research, algorithm design, and program development |

**Project Background**

This project was commissioned by an automotive tool manufacturer to investigate automated visual inspection methods for Wheel Wrenches used in automotive tire changing operations.

The project began in January 2025 with preliminary preparation, including imaging setup design and image data acquisition at the company.

From March to May 2025, as part of a university–industry collaborative research arrangement, I conducted intensive research and technical validation in a laboratory at Chubu University under the guidance of a university professor.

## 2. Project Objectives

The objective was to investigate and develop an automated surface defect detection method based on image processing, targeting the following types of abnormalities on Wheel Wrench products:

- Discoloration
- Residue / Staining
- Surface Contamination

The main research objectives were:

1. Design an image acquisition setup suitable for product surface inspection and investigate the effects of camera and lighting conditions on image quality.
2. Apply image preprocessing and segmentation techniques to extract stable inspection regions.
3. Investigate traditional image processing algorithms for automated detection of abnormal surface regions.
4. Evaluate the detection performance and applicability of different algorithms through experiments and result analysis.
5. Analyze false positives and algorithm limitations, and explore potential directions for further improvement.

## 3. Technical Approach

### 3.1 Image Acquisition Planning

Before conducting research at Chubu University, I was responsible for designing the image acquisition setup for the inspection task.

Key activities:

- Planned product imaging methods and image acquisition workflows.
- Considered imaging factors such as camera configuration, lighting conditions, and product positioning.
- Collected image samples under different product conditions.
- Organized NG / OK image samples to prepare the dataset for subsequent algorithm development and evaluation.

NG images represented products containing defects or abnormalities, while OK images served as reference samples of normal product conditions.

### 3.2 Data Segmentation

Processed the original product images to extract the inspection areas, dividing the target into left and right regions for separate image processing.

During the research, I explored region extraction approaches beyond conventional fixed-mask methods. Techniques involving brightness histogram analysis and synchronous addition were investigated to improve the adaptability of region extraction to positional variations.

### 3.3 Image Preprocessing

Applied preprocessing techniques to the segmented image regions.

Main processing methods:

- Normalization: Image intensity normalization.
- Brightness Correction: Compensation for brightness variations.
- Morphological Processing: Morphological operations for image refinement.

These preprocessing steps aimed to improve image consistency and provide relatively stable input for subsequent noise reduction and abnormal region extraction.

### 3.4 Noise Reduction

Investigated and compared different image denoising methods.

Methods studied:

- Non-Local Means (NLM)
- Median Blur

Conducted experiments to analyze how different denoising methods affected surface details, image noise, and potential defect features, while examining their underlying principles and applicable conditions.

### 3.5 Defect Candidate Extraction

After denoising, thresholding and region labeling techniques were applied to extract candidate abnormal regions.

Main processing steps:

1. **Thresholding:** Identify potential abnormal regions based on image intensity characteristics.
2. **Labeling:** Label connected regions and extract candidate areas for further analysis.

The objective was to investigate automated surface defect detection by analyzing abnormal brightness patterns and regional characteristics.

### 3.6 Frequency Domain Analysis

In addition to spatial-domain image processing, I also studied frequency-domain analysis based on the Fourier Transform.

By examining high- and low-frequency components in images, I explored the characteristics of different frequency components and their potential relationships with product surface features and defects.

## 4. My Contributions

Independently responsible for the research and development work, covering the process from preliminary image data preparation to algorithm experimentation and result analysis.

**Image Acquisition & Dataset Preparation**

- Designed the product image acquisition setup.
- Planned imaging conditions and collected NG / OK image samples.
- Organized image data for subsequent experiments.

**Image Processing Algorithm Development**

- Designed the image processing workflow.
- Developed image processing programs using OpenCV.
- Implemented and tested image preprocessing, region segmentation, denoising, and defect candidate extraction methods.

**Experimental Analysis & Optimization**

- Compared the performance of different image processing methods through experiments.
- Analyzed defect detection results and false positives.
- Iteratively adjusted algorithm parameters and processing workflows based on experimental results.
- Investigated how different product surface characteristics affected detection performance.

**Research Reporting**

- Documented the research process and experimental results.
- Prepared the final research presentation in PowerPoint.
- Presented project progress, technical challenges, and research findings.

## 5. Technical Studies & Practical Exercises

In addition to the industrial surface defect detection research, I participated in four technical study areas assigned by the supervising professor during my research period at Chubu University.

Each area included theoretical instruction and practical exercises. Through a combination of theoretical learning and hands-on practice, I expanded my knowledge of digital signal processing, image processing, and artificial intelligence.

### 5.1 Digital Filters

Studied the fundamental principles and design methods of digital filters, as well as their applications in signal processing.

Key learning topics and practical exercises:

- Fundamental principles and operating mechanisms of digital filters.
- Low-pass filter design and applications.
- High-pass filter design and applications.
- Effects of filter characteristics and parameter variations on signal processing results.
- Understanding filter design approaches and application scenarios through practical exercises.

### 5.2 Image Processing

Studied fundamental digital image processing concepts and commonly used algorithms through theoretical instruction and practical exercises.

Key learning topics and practical exercises:

- Image Filtering
- Edge Detection
- Fourier Transform
- Spatial-domain and frequency-domain image analysis.
- Comparison of the principles and processing results of different image processing methods.

These exercises further developed my understanding of image filtering, edge feature extraction, and frequency-domain analysis. Some of the concepts were also applied to the Wheel Wrench surface defect detection research.

### 5.3 Audio Processing

Explored digital audio signal processing techniques beyond image processing, broadening my understanding of digital signal processing applications.

Key learning topics and practical exercises:

- Audio Signal Processing
- Waveform Analysis
- Frequency Spectrum Analysis
- Audio Filtering
- Noise Reduction

Through audio file processing and related exercises, I learned to analyze audio signals in both the time and frequency domains, and gained an understanding of filtering and noise reduction techniques in audio processing.

### 5.4 Neural Networks & AI

Studied fundamental concepts in artificial neural networks and artificial intelligence, gaining an introductory understanding of data-driven intelligent information processing.

Key learning topics:

- Fundamental concepts of Artificial Neural Networks.
- Neural Network Architecture.
- Neural Network Training principles.
- Basic mechanisms of neural network operation.
- Applications of AI technologies in information processing.

Through theoretical instruction and related exercises, I developed an introductory understanding of neural network structures, learning mechanisms, and training principles.

This part of the study focused on theoretical learning and introductory exercises. I did not independently develop or train neural network models during this period.

### 5.5 Learning Outcomes

Through more than three months of technical studies and practical exercises, I gained exposure to four interconnected technical fields:

- **Digital Signal Processing:** Studied the design principles of low-pass and high-pass filters and developed an understanding of digital filtering techniques.
- **Image Processing:** Practiced image filtering, edge detection, and Fourier Transform-based image analysis.
- **Audio Processing:** Explored digital audio signal processing through audio file manipulation, waveform analysis, frequency spectrum analysis, and noise reduction exercises.
- **Neural Networks & AI:** Developed a fundamental understanding of artificial neural network structures, operating mechanisms, and training principles.

These learning experiences broadened my understanding of different types of digital signals and intelligent information processing, providing a theoretical foundation for further study in computer vision, machine learning, and artificial intelligence.

## 6. Academic Collaboration & Technical Discussions

During the university research period, I held two scheduled discussions per week with the supervising professor at Chubu University.

**Technical Lectures**

The professor provided technical instruction across four subject areas:

1. Digital Filters
2. Image Processing
3. Audio Processing
4. Neural Networks & AI

**Research Progress Discussions**

Regular discussions were conducted to report research progress, present experimental results, and address technical challenges encountered during development.

The professor provided feedback, raised technical questions, and offered guidance on potential solutions and subsequent research directions.

By combining structured technical learning with practical industrial research, I further developed my understanding of the theoretical foundations and practical applications of image processing and related technologies.

## 7. Research Outcomes

The research produced the following intermediate findings and outcomes:

### 7.1 Exploration of Adaptive Region Segmentation Methods

Explored inspection region extraction approaches based on brightness histogram analysis and synchronous addition.

Compared with conventional fixed-mask extraction methods, this approach provided an opportunity to investigate how region segmentation could better accommodate variations in product positioning.

### 7.2 Improved Understanding of Image Denoising Methods

Developed a deeper understanding of representative denoising algorithms, including Non-Local Means (NLM), through practical experimentation.

Compared different methods to analyze their effects on product surface details and abnormal region detection, as well as their respective advantages and limitations.

### 7.3 Understanding of Spatial and Frequency Domain Analysis

Expanded my knowledge beyond spatial-domain image processing by studying Fourier Transform-based frequency-domain analysis.

Developed an introductory understanding of high- and low-frequency components and their potential relationships with product surface characteristics.

### 7.4 Preliminary Validation of Surface Defect Detection Feasibility

Conducted preliminary experiments using the collected image dataset to investigate the feasibility of automatically detecting surface discoloration, residue marks, and contamination.

The experimental results demonstrated the potential of image processing-based inspection methods. However, false positives remained under certain product and surface conditions, indicating the need for further optimization.

## 8. Challenges & Limitations

### 8.1 False Positives Caused by Surface Reflectance Variations

Different products exhibited variations in surface reflectance and surface finishing conditions.

Under the existing image processing parameters, defects with relatively low reflectance could be detected on certain products. However, similar conditions on other products could generate noise-related false positives.

As a result, a single parameter configuration was insufficient to accommodate all variations in product surface characteristics.

### 8.2 False Positives Caused by Natural Surface Textures

Some products contained inherent surface textures or patterns introduced during the manufacturing process.

The positions and shapes of these textures varied across products, making them difficult to distinguish from actual defects using conventional image processing algorithms.

Since these patterns lacked consistent spatial characteristics, rule-based image processing methods alone were insufficient to reliably differentiate natural surface textures from genuine defects.

### 8.3 Limited Inspection Coverage

During the research period, algorithm development and experimental validation primarily focused on a specific product area (Area A).

Other product areas required further investigation to determine their imaging characteristics and the suitability of existing detection methods.

## 9. Future Work

At the conclusion of the university research period, the following activities were originally planned for continuation after returning to the company:

1. **Imaging Environment Re-evaluation**
   - Investigate camera and lighting conditions in the actual production or inspection environment.
   - Acquire new image samples based on the actual imaging conditions.
   - Adjust image preprocessing and detection algorithms accordingly.

2. **False Positive Reduction**
   - Further investigate methods for suppressing noise-related false positives.
   - Optimize existing image processing parameters and detection workflows.

3. **Machine Learning Integration**
   - Explore the potential integration of machine learning methods.
   - Investigate approaches to distinguish natural product surface textures from actual defects.

4. **Expansion of Inspection Coverage**
   - Extend research to product areas beyond Area A.
   - Explore image processing and defect detection methods suitable for different product regions.

**Project Follow-up Status**

The activities described above were proposed as future research directions at the time of project completion. Due to subsequent project assignments within the company, this research was not continued, and these planned activities were not fully implemented or completed.

## 10. Technologies & Methods

**Development Environment**

- Visual Studio Code
- C++
- OpenCV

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

## 11. Project Summary

This project was an industrial computer vision research initiative focused on the automated inspection of real-world manufactured products.

I independently handled the main technical aspects of the research, from initial imaging setup design and image data acquisition to image preprocessing, traditional image processing algorithm development, and experimental analysis.

Through intensive research at Chubu University, I strengthened my understanding of digital filtering, image processing, and frequency-domain analysis. More importantly, I gained practical insight into the applicability and limitations of conventional rule-based image processing methods in complex industrial surface inspection scenarios.

This research experience provided a practical foundation for my subsequent work in industrial visual inspection, computer vision, and AI-driven engineering automation.
