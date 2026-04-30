# AI-Driven Quality Assurance for Sustainable Recycling of Excavated Construction Materials

> A research project by Group 4 — KTH Digitalisation and Innovation for Sustainable Development (AL1523)  
> In collaboration with **Ecoloop AB**

---

## Overview

Sweden generates between 100–200 million tons of excavated construction materials annually, yet a large portion goes underutilized due to inconsistent quality assessment. This project investigates the use of **AI-driven image analysis** to improve quality assurance (QA) of recycled aggregates, supporting Sweden's goal of recycling 70% of such materials by 2030.

The report reviews existing sensor-based QA methods, evaluates deep learning models for aggregate material classification, and analyzes the cost-effectiveness of cloud vs. local computing deployments.

---

## Project Members

| Name | Role |
|---|---|
| Arnob Dey Sarker | Project member |
| Gustav Eriksson | Project member |
| Kristians Vinters | Project member |
| Praanto Samadder | Project member |
| Rushil Garg | Project member |

**Supervisors:** Xi Lilian (KTH), Fredrick Regnell (Ecoloop)  
**Submitted:** March 4, 2025

---

## Problem Statement

Traditional manual quality control for recycled aggregates involves sampling small fractions of material — insufficient for ensuring consistent quality across hundreds of tons. Contaminants such as concrete, bricks, glass, and organic matter remain difficult to detect at scale, limiting the reuse potential of processed materials.

---

## Objectives

- Evaluate AI-driven image classification for determining aggregate usability
- Assess data collection and labeling challenges for model training
- Develop guidelines for cost-effective AI implementation in material classification

---

## Key Findings

### Sensor Technologies
Four sensing modalities were reviewed for applicability to aggregate QA:

| Sensor | Strengths | Limitations |
|---|---|---|
| **RGB Camera** | Low cost, no calibration needed | Cannot detect chemical composition |
| **Near-Infrared (NIR)** | Molecular composition analysis | ~10× more expensive than RGB |
| **X-ray Transmission (XRT)** | Density-based differentiation | Safety requirements, high cost |
| **LIBS** | Elemental composition analysis | $60K–$100K, requires calibration |

RGB cameras are recommended as the starting point due to cost-effectiveness. NIR is the logical next step if visual differentiation proves insufficient.

### AI Model Approaches

| Approach | Best Result | Notes |
|---|---|---|
| Object Detection (YOLOv5) | mAP: 0.948 | Strong, but requires large labeled datasets |
| Instance Segmentation (YOLOACT) | mAP: 0.339 | Struggles with overlapping objects |
| **Semantic Segmentation** | mIoU: 0.617 | **Recommended** — best balance of accuracy and labeling effort |
| Classification (ResNet34) | 97% accuracy | Requires separate object extraction stage |
| Regression (Vision Transformer) | MAE: 0.068 | Needs numerical distribution labels |

**Semantic segmentation** is identified as the most practical approach for real-time conveyor belt classification, offering a good balance between model accuracy and the effort required to prepare training data.

### Recommended Models
- **DINOv2** — versatile pretrained vision transformer (142M image dataset)
- **Segment Anything** — high-performing for semantic segmentation tasks
- **YOLOv12** — for real-time object detection use cases

### Computing Costs

**Cloud (recommended for prototyping):**
| Provider | GPU Config | Price |
|---|---|---|
| Google Cloud | 4× Nvidia T4 | $0.35/hr |
| Hyperstack | Nvidia H100 | $1.90/hr |
| Amazon AWS | 4× Nvidia A100 | $32.77/hr |

**Local (recommended at scale):**  
A single-rack setup with one or two GPUs is sufficient for Ecoloop's use case. Full cost-benefit analysis should follow prototype validation.

---

## Sustainability Impact

This project supports several UN Sustainable Development Goals:

- 🏙️ **SDG 11** — Sustainable Cities and Communities
- ♻️ **SDG 12** — Responsible Consumption and Production
- 🌍 **SDG 13** — Climate Action

Recycling construction aggregates reduces CO₂ emissions to approximately **1/7** and energy consumption to **1/6** compared to extracting new raw materials.

---

## Contact

**Ecoloop AB**  
Alexander Virgin — Analytiker Klimat och cirkulär ekonomi  
📧 alexander.virgin@ecoloop.se  
📞 +46 (0)70 166 14 70  
🌐 [www.ecoloop.se](https://www.ecoloop.se)  
📍 Ringvägen 100, 118 60 Stockholm, Sverige
