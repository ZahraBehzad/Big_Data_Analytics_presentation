# SDCADA: Domain Adaptation for Time Series

Presentation for the **Big Data Analytics** course at the University of Tabriz, Faculty of Electrical and Computer Engineering (July 2026).

**Presented by:** Zahra Behzad  
**Instructor:** Dr. Salehpour

📊 [View the slides](SDCADA_Time_Series_Domain_Adaptation.pptx)

## Overview

Models trained on one time-series dataset often perform poorly on another, for example on a new patient or a new machine. This is known as *domain shift*. These slides explain **SDCADA**, a method for unsupervised domain adaptation, where the target data has no labels.

## Key ideas

- **Cross-domain mixup** blends source and target sequences to reduce differences between samples.
- A **Channel Recalibration Module** emphasizes useful features and suppresses noise.
- An **auto-regressive discriminator** uses adversarial learning to align the overall (marginal) distributions.
- A **teacher model** uses confident pseudo-labels to align the class-specific (conditional) distributions.
- **Contrastive learning** pulls samples and their mixup variants closer together.

The slides also compare SDCADA with earlier methods on sleep staging, human activity recognition and fault diagnosis.

## Reference

This presentation is based on the following paper. The method and results belong to its authors.

Guangju Yang, Tian-jian Luo, Xiaochen Zhang. “Self-supervised deep contrastive and auto-regressive domain adaptation for time-series based on channel recalibration.” *Engineering Applications of Artificial Intelligence*, vol. 145, 2025. https://doi.org/10.1016/j.engappai.2025.110280
