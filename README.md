# QualityNet: A Multi-Stream Fusion Framework for Blind Image Quality Assessment

[![Paper](https://img.shields.io/badge/Paper-Scientific%20Reports-blue)](https://doi.org/10.1038/s41598-024-77076-4)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![TensorFlow](https://img.shields.io/badge/Framework-TensorFlow-orange)
![Task](https://img.shields.io/badge/Task-Blind%20IQA-green)

## Overview

This repository provides the implementation of **QualityNet**, a deep learning framework for Blind Image Quality Assessment (BIQA), published in *Scientific Reports* (Nature Portfolio).

QualityNet estimates perceptual image quality without requiring a pristine reference image. The proposed framework integrates complementary representations from parallel ResNet- and EfficientNet-based feature extraction streams, employing spatial and channel attention to emphasize perceptually relevant information. A quality-aware loss function jointly optimizes prediction accuracy and correlation with subjective human quality scores.

The framework was evaluated on four benchmark datasets encompassing authentic and synthetic image distortions, demonstrating strong agreement with human perceptual judgments and cross-dataset generalization.

**Paper:** [QualityNet: A multi-stream fusion framework with spatial and channel attention for blind image quality assessment](https://www.nature.com/articles/s41598-024-77076-4)

## Key Contributions

- **Multi-Stream Feature Extraction:** Integration of complementary deep representations from two parallel neural network backbones.
- **Spatial Attention:** Emphasis on perceptually significant spatial regions.
- **Channel Attention:** Adaptive weighting of informative feature channels.
- **Feature Fusion:** Integration of complementary representations for perceptual quality prediction.
- **Quality-Aware Loss:** Joint optimization of Mean Absolute Error (MAE) and Pearson Linear Correlation Coefficient (PLCC).
- **Model Interpretability:** Grad-CAM-based visualization of regions contributing to quality predictions.
- **Generalization:** Evaluation across authentic and synthetically distorted image datasets.

## Benchmark Datasets

The datasets used in this research are publicly available for research and development purposes through their respective repositories.

| Dataset | Distortion Type | Download |
|---|---|---|
| TID2013 | Synthetic | [Dataset](https://www.ponomarenko.info/tid2013.htm) |
| LIVE Challenge (LIVE-C) | Authentic | [Dataset](http://live.ece.utexas.edu/research/ChallengeDB/) |
| KonIQ-10k | Authentic | [Dataset](https://database.mmsp-kn.de/koniq-10k-database.html) |
| BIQ2021 | Authentic | [Dataset](https://github.com/nisarahmedrana/BIQ2021) |

Users should comply with the respective dataset licenses and usage conditions.

## Evaluation Metrics

The framework is evaluated using standard image quality assessment metrics:

- Pearson Linear Correlation Coefficient (PLCC)
- Spearman Rank-Order Correlation Coefficient (SROCC)
- Kendall Rank-Order Correlation Coefficient (KROCC)

Detailed experimental results, comparative evaluations, ablation studies, and methodological descriptions are available in the published article.

## Dependencies

- Python 3.x
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Getting Started

Clone the repository:

```bash
git clone https://github.com/nisarahmedrana/AttentionFusionIQA.git
cd AttentionFusionIQA
```

Install the required dependencies:

```bash
pip install tensorflow keras numpy matplotlib scikit-learn notebook
```

Download the required datasets, configure the corresponding dataset paths, and open `AttentionFusionIQA.ipynb` to access the model implementation.

## Publication

Aslam, M. A., Wei, X., Khalid, H., Ahmed, N., Shuangtong, Z., Liu, X., & Xu, Y. (2024). QualityNet: A multi-stream fusion framework with spatial and channel attention for blind image quality assessment. *Scientific Reports*, 14, 26039.

**DOI:** [10.1038/s41598-024-77076-4](https://doi.org/10.1038/s41598-024-77076-4)

## Citation

If you use this implementation or build upon this research, please cite:

```bibtex
@article{aslam2024qualitynet,
  title={QualityNet: A multi-stream fusion framework with spatial
         and channel attention for blind image quality assessment},
  author={Aslam, Muhammad Azeem and Wei, Xu and Khalid, Hassan
          and Ahmed, Nisar and Shuangtong, Zhu and Liu, Xin
          and Xu, Yimei},
  journal={Scientific Reports},
  volume={14},
  pages={26039},
  year={2024},
  doi={10.1038/s41598-024-77076-4}
}
```

## Contributions and Contact

Contributions, suggestions, and discussions are welcome. For technical questions, please open an issue in this repository.
