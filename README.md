# White-Box Evasion Attacks on the BelgiumTS (BTSC) Dataset

Applying four white-box evasion attacks against two deep learning classification models on the [BelgiumTS (BTSC)](https://btsd.ethz.ch/shareddata/) dataset.

---

## Overview

This project implements four white-box evasion attacks against two deep learning classification models trained on the Belgium Traffic Sign Classification (BTSC) dataset. The models used are **VGG16** and **ResNet50**, and the attacks implemented are:

- **FGSM** — Fast Gradient Sign Method
- **PGD** — Projected Gradient Descent
- **DeepFool**
- **Carlini & Wagner L2 (C&W)**

---

## Dataset

The project uses the [Belgium Traffic Sign Classification (BTSC)](https://btsd.ethz.ch/shareddata/) dataset, a subset of the full Belgium Traffic Sign dataset.

| Split | Images |
|---|---|
| Training | 4,591 |
| Test | 2,534 |
| Classes | 62 |

---

## Libraries & Frameworks

| Library | Used for |
|---|---|
| [PyTorch](https://pytorch.org/) | Model implementation and training |
| [CleverHans](https://github.com/cleverhans-lab/cleverhans) | FGSM and PGD attacks |
| [Adversarial Robustness Toolbox (ART)](https://adversarial-robustness-toolbox.readthedocs.io/en/latest/modules/attacks/evasion.html) | DeepFool and Carlini & Wagner L2 attacks |

---

## Methodology

**Step 1 — Train classifiers**  
VGG16 and ResNet50 are trained on the BTSC dataset.

**Step 2 — Non-targeted adversarial examples**  
Four attacks are applied to the test set using five perturbation magnitudes:

```
epsilons = [0, 5/255, 10/255, 20/255, 50/255]
```

**Step 3 — Targeted adversarial examples**  
Targeted white-box evasion attacks are created using FGSM, PGD, DeepFool, and Carlini & Wagner L2.

---

## Code

The full implementation is available in the following Jupyter Notebook:

[ADML_GitHub.ipynb](https://github.com/AzadehNk/White-box-evasion-attacks-on-the-BelgiumTS-BTSC-dataset/blob/main/ADML_%20GitHub.ipynb)

---

## Acknowledgements

Developed as part of CS 404/504 – Adversarial Machine Learning (Spring 2021) under the supervision of Dr. Vakanski at the Computer Science Department at the University of Idaho.  
Course page: [CS 504 – Adversarial Machine Learning](https://www.webpages.uidaho.edu/vakanski/CS_504.html)
