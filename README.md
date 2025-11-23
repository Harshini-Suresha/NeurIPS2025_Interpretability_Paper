# A Multi-Method Interpretability Framework for Probing Cognitive Processing in Deep Neural Networks Across Vision and Biomedical Domains

### **Status:**  
*Selected for presentation at the NeurIPS 2025 Workshops:*  
- **SPIGM — Symmetry & Geometry in Machine Learning**  
- **Reliable ML from Unreliable Data**  
*California, USA*

---

## **Overview**

This repository contains the abstract and overview of my research paper titled:

**“A Multi-Method Interpretability Framework for Probing Cognitive Processing in Deep Neural Networks Across Vision and Biomedical Domains.”**

The full manuscript will be made publicly available **after the NeurIPS 2025 workshop presentation (December 2025)** in accordance with conference guidelines.

---

## **What This Work Addresses**

Modern deep neural networks—especially in vision and biomedical applications—often behave as high-performing but opaque systems.  
This work introduces a **multi-method interpretability framework** that unifies:

- **Grad-CAM**  
- **FullGrad**  
- **RISE**  
- **TCAV (Concept Activation Vectors)**  

across both **CNN** and **Vision Transformer** architectures.

The goal is to probe the *cognitive process flow* inside models and understand:

- What features they attend to  
- How visual concepts activate internal representations  
- Whether decision pathways are stable, causal, and biologically meaningful  

---

## **Key Contributions**

- A unified pipeline combining gradient-based, perturbation-based, and concept-based interpretability  
- Novel cross-domain evaluation:
  - **Vision datasets**  
  - **Biomedical imaging and feature-based datasets**
- Quantitative scoring using:
  - p-score  
  - BIC / AIC heuristics  
  - Confidence and Brier calibration  
- A proposed scoring formulation for explaining *multi-head transformer attention* through concept alignment

---

## **Abstract**

Interpretable deep learning remains a central challenge across high-stakes domains such as agriculture, healthcare, and vision-based diagnostics. We present TriggerNet, a novel framework that integrates Grad-CAM, RISE, FullGrad, and TCAV to generate class-discriminative, high-fidelity explanations. TriggerNet is evaluated on three diverse datasets: (i) Red Palm Mite-affected plants (11 species, 4 disease stages), (ii) MedMNIST (PathMNIST, OrganMNIST), and (iii) CIFAR-10. Our framework leverages CNNs, EfficientNet, MobileNet, Vision Transformers, and ResNet50, combined with Snorkel-based supervision. Quantitatively, TriggerNet achieves accuracies of 97.3% (plants), 94.2% (PathMNIST), and 92.8% (CIFAR-10), while improving interpretability with a 21.4% p-score gain and 16.7% lower Brier score. Qualitatively, TriggerNet produces focused, meaningful visual explanations as it aligns with anatomical features in medical scans, localizes plant symptoms like yellowing and webbing with near-human accuracy, and highlights object boundaries over background noise in CIFAR-10.

---
