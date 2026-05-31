\# Fruit Freshness Detection Using FreeMatch



A Computer Vision and Semi-Supervised Deep Learning Approach  

\*\*Charles Darwin University — Group 25\*\*



\## Overview

This project implements a fruit freshness classification system using the FreeMatch 

semi-supervised learning algorithm with a Vision Transformer (ViT-Small) backbone, 

trained on 71,303 images across 26 fresh and rotten fruit/vegetable classes.



\## Results

| Model | Algorithm | Backbone | Accuracy |

|-------|-----------|----------|----------|

| Primary | FreeMatch | ViT-Small | 94.74% |

| Comparison | FixMatch | ViT-Small | 94.60% |

| Comparison | FreeMatch | ResNet50 | 55.16% |



\## Dataset

Kaggle Food Freshness Dataset — 71,303 images, 26 classes  

Split: 10% labeled / 80% unlabeled / 10% test



\## Requirements

\- Python 3.10+

\- PyTorch 2.0

\- SemiLearn

\- torchvision, timm, scikit-learn, matplotlib



\## How to Run

1\. Open the notebook in Google Colab

2\. Upload your `kaggle.json` API key when prompted

3\. Run all cells in order

4\. Trained model saves to `/content/saved\_model/`



\## Team

\- Akhil Babu (S386313)

\- Athira Chittethu Raju (383481)

\- Robiul Islam (S386752)

\- Thakeya Mojtari Fahim (S383636)



\*\*Supervisor:\*\* Thuseethan Selvarajah

