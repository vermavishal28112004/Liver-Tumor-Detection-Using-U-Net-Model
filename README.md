# Liver Tumor Detection Using U-Net Model

Automated liver tumor detection and segmentation from medical scans using a U-Net deep learning model. Implements data preprocessing with NiBabel and OpenCV, and model training pipelines using TensorFlow/Keras, fastai, and scikit-learn.

[![Open In Kaggle](https://img.shields.io/badge/Open_in_Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/code/vvup132004/liver-tumor-detection-using-u-net-model)

## Overview
This project focuses on medical image segmentation to accurately identify and localize liver tumors using a U-Net architecture. Originally developed in a Kaggle notebook, the pipeline covers everything from loading NIfTI medical imaging data to training and evaluating the deep learning model.

## Tech Stack & Libraries
* **Deep Learning & Modeling:** TensorFlow / Keras (`Model`, `layers`, `Adam`), fastai (`fastai.basics`, `fastai.vision.all`, `fastai.data.transforms`)
* **Medical Image Processing:** NiBabel (`nibabel`), OpenCV (`cv2`), Pillow (`PIL`), `imageio`
* **Data Manipulation & Visualization:** NumPy, Pandas, Matplotlib, scikit-learn (`train_test_split`)
* **Utilities:** `tqdm`, `ipywidgets`, `glob`, `os`, `random`

## Project Structure
* **Data Preprocessing:** Loading medical scans, handling 2D/3D slices, and splitting datasets into training and validation sets using `train_test_split`.
* **Model Architecture:** U-Net convolutional neural network built for precise pixel-level segmentation.
* **Training & Evaluation:** Optimized with the Adam optimizer and monitored with progress tracking (`tqdm`).

## How to Run
1. Download or clone this repository using: `git clone https://github.com/vermavishal28112004/Liver-Tumor-Detection-Using-U-Net-Model.git`
2. Open the uploaded Jupyter Notebook (`.ipynb`) in **Kaggle**, **Google Colab**, or a local **Jupyter** environment.
3. Ensure the required libraries (`tensorflow`, `fastai`, `nibabel`, `opencv-python`, `scikit-learn`, `matplotlib`, `tqdm`) are installed.
4. Run the cells sequentially to load dependencies, preprocess the scans, and train/evaluate the U-Net model.

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
