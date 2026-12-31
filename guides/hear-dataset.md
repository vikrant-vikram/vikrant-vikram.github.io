## Overview

HEAR is a comprehensive Acoustic Side-Channel Attack (ASCA) research dataset developed to study the security and privacy implications of keyboard acoustics under realistic conditions.

It is the official dataset accompanying our ACM AsiaCCS 2026 paper, **DECKER: Domain-invariant Embedding for Cross-Keyboard Extraction and Recognition**.

HEAR addresses limitations in existing acoustic side-channel datasets by incorporating diversity across participants, keyboards, recording devices, and environmental conditions.

**GitHub:** [vikrant-vikram/Hear-Dataset](https://github.com/vikrant-vikram/Hear-Dataset)

**Publication:** [ACM AsiaCCS 2026](https://doi.org/10.1145/3779208.3805984)

## Dataset at a Glance

| Attribute | Description |
|-----------|-------------|
| Participants | 53 |
| Keyboards | 37 |
| Acoustic environments | 3 |
| Recording modalities | 3 |
| Typing format | Continuous text |
| Research domain | Acoustic side-channel security |
| Associated framework | DECKER |
| Publication venue | ACM AsiaCCS 2026 |

## Dataset Characteristics

### Participant Diversity

HEAR incorporates participants with diverse typing behaviours, genders, and handedness profiles to support research on user-independent acoustic representation learning.

### Keyboard Diversity

The dataset includes recordings from different keyboard technologies and devices, supporting research on generalization across hardware.

### Environmental Diversity

Recordings encompass three realistic acoustic environments:

- Quiet environments.
- Moderately noisy environments.
- High-noise environments.

### Recording Modalities

The dataset includes three recording settings:

- External microphone.
- Device microphone.
- VoIP-based audio capture.

### Continuous Text

Unlike datasets restricted to isolated key presses, HEAR includes continuous text recordings that better represent natural typing behaviour.

## Research Objectives

HEAR is designed to support research across three principal dimensions.

| Research dimension | Objective |
|--------------------|-----------|
| Keyboard Generalization | Evaluate robustness across different keyboards. |
| Noise Adaptation | Understand the impact of environmental noise. |
| User Bias | Evaluate generalization across different participants. |

The dataset also supports broader investigations into acoustic representation learning, domain adaptation, privacy, and defensive side-channel research.

## Associated Research: DECKER

DECKER is a domain-invariant acoustic representation learning framework introduced alongside HEAR.

The research investigates how acoustic representations generalize across different users, keyboards, and recording conditions. It highlights the privacy implications of acoustic information leakage and motivates stronger protective mechanisms.

**Conference:** ACM Asia Conference on Computer and Communications Security (AsiaCCS 2026)

**Authors:** Bikrant Bikram Pratap Maurya, Nitin Choudhury, Daksh Agarwal, and Arun Balaji Buduru.

## Dataset Access

Visit the official GitHub repository for dataset information, release details, and access instructions.

- [GitHub Repository](https://github.com/vikrant-vikram/Hear-Dataset)
- [Dataset Releases](https://github.com/vikrant-vikram/Hear-Dataset/releases)
- [Published Paper](https://doi.org/10.1145/3779208.3805984)

## Citation

If you use HEAR or DECKER in your research, please cite:

```bibtex
@inproceedings{maurya2026decker,
  author    = {Maurya, Bikrant Bikram Pratap and
               Choudhury, Nitin and
               Agarwal, Daksh and
               Buduru, Arun Balaji},
  title     = {DECKER: Domain-invariant Embedding for
               Cross-Keyboard Extraction and Recognition},
  booktitle = {Proceedings of the ACM Asia Conference
               on Computer and Communications Security},
  year      = {2026},
  pages     = {1707--1720},
  publisher = {Association for Computing Machinery},
  doi       = {10.1145/3779208.3805984},
  url       = {https://doi.org/10.1145/3779208.3805984}
}
```

## Responsible Use

HEAR is intended for academic research, privacy assessment, and defensive security evaluation. Researchers should respect participant privacy and conduct experiments only on authorized data and systems.
