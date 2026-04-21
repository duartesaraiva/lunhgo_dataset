# [Multiple Instance Learning for Lung Ultrasound Severity Classification: A Video-Level Deep Learning Framework]

This repository contains the dataset and documentation for the paper "Multiple Instance Learning for Lung Ultrasound Severity Classification: A
Video-Level Deep Learning Framework".

## Dataset Overview
[cite_start]The **LUNHGO** (Lung Ultrasound - Hospital Garcia de Orta) dataset consists of linear-probe ultrasound recordings from a cohort of 38 COVID-19 patients[cite: 739, 742]. 

* [cite_start]**Total Videos**: 671 LUS recordings[cite: 742].
* [cite_start]**Probe Type**: High-frequency linear probe (Philips Lumify, L12-4 MHz)[cite: 740].
* [cite_start]**Clinical Setting**: Emergency Department triage[cite: 740].
* [cite_start]**Labels**: Expert-derived semi-quantitative scores (0, 1, and 2)[cite: 749, 750, 751].

## Data Structure
The data is organized by Patient ID and Session. Each file is named using the following convention:
`PatID_SessionID_VideoID.mp4`

### Severity Scoring System
[cite_start]Videos are labeled according to the following criteria[cite: 749, 750]:
* [cite_start]**Score 0**: Absence of Vertical Artifacts (VAs)[cite: 749].
* [cite_start]**Score 1**: One to three regular VAs[cite: 750].
* [cite_start]**Score 2**: More than four or confluent VAs[cite: 750].

## Data Stratification Note
For model development, we recommend a **label-stratified splitting strategy**. Given the cohort size ($N=38$), a patient-level split may lead to class scarcity and imbalanced folds. Video-level stratification allows for:
1. **Acoustic Window Diversity**: Capturing unique regional anatomical factors (e.g., proximity to liver/spleen or pleural orientation).
2. **Pathological Heterogeneity**: Accounting for the "patchy" nature of COVID-19, where different regions in the same patient may have different scores.

[cite_start]This approach has been validated against independent external cohorts (BEDLUS, POCOVID, COVID-BLUES), maintaining an AUC > 0.900[cite: 682, 997].

## Usage and Citation
If you use this dataset in your research, please cite our work:
[Insert your BibTeX or Citation here]

## License
This dataset is provided under the [e.g., CC BY 4.0] License.
