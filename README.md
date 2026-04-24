# Banana Classification CNN

## Objective
The objective of this Convolutional Neural Network (CNN) model is to automatically classify bananas into one of four categories—overripe, ripe, rotten, or unripe—based on their image. The model leverages transfer learning using the EfficientNetV2B0 architecture and is trained on a balanced dataset of banana images. It is designed to assist in accurate and efficient banana ripeness classification for agricultural or commercial use.

## Tech Stack
* **Framework:** TensorFlow / Keras
* **Architecture:** EfficientNetV2B0
* **Libraries:** NumPy, Matplotlib, Seaborn

## Dataset
The dataset used in this project is the **Banana Classification** dataset from Kaggle.
* **Format:** Folders divided into `train`, `test`, and `valid`.
* **Classes:** Overripe, Ripe, Rotten, Unripe.
* **Source:** https://www.kaggle.com/datasets/atrithakar/banana-classification

## How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Run the notebook: `CNN_BANANA-CLASSIFICATION.ipynb`