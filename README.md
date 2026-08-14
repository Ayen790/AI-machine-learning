# AI & Machine Learning — Animal Subspecies Classification

A personal AI and Machine Learning project focused on building an image classification pipeline for identifying five different animal classes.

The project covers the complete workflow from **data preparation and preprocessing to deep learning model training and model evaluation**.

## Project Overview

The project is divided into three stages:

1. **Data Engineering** — Collecting, cleaning and preparing the image dataset
2. **Data Science** — Training and fine-tuning deep learning models using transfer learning
3. **Data Analysis** — Analysing and comparing model performance

## Dataset

The dataset contains images from five animal classes:

* Siberian Tiger
* Bengal Tiger
* African Lion
* Snow Leopard
* Cheetah

A total of **930 cleaned images** were prepared for the classification task.

The images were:

* Collected using an image crawler
* Converted to RGB format
* Resized to **224 × 224 pixels**
* Renamed and organised by class
* Split into:

  * **70% Training**
  * **15% Validation**
  * **15% Testing**

A dataset summary was also generated in CSV format.

## Machine Learning Models

Three convolutional neural network (CNN) architectures were evaluated using transfer learning:

* **ResNet50**
* **DenseNet121**
* **MobileNetV3**

The models were trained using TensorFlow/Keras with data augmentation and fine-tuning.

## Model Performance

| Model           | Best Validation Accuracy |        mAP | Training Time |
| --------------- | -----------------------: | ---------: | ------------: |
| ResNet50        |                   39.57% |     36.52% |      15.3 min |
| **DenseNet121** |               **91.37%** | **91.60%** |      15.3 min |
| MobileNetV3     |                   38.13% |     38.39% |       5.1 min |

### Best Performing Model

**DenseNet121** achieved the strongest overall performance in this project:

* Best Validation Accuracy: **91.37%**
* mAP: **91.60%**
* Parameters: **7,694,917**

Based on these results, DenseNet121 was the best-performing model among the three architectures tested.

## Project Structure

```text
AI-machine-learning/
│
├── Notebook_1_Data_Engineer.ipynb
├── Notebook_2_Data_Scientist.ipynb
├── Notebook_3_Data_Analyst.ipynb
└── README.md
```

## Notebook 1 — Data Engineering

`Notebook_1_Data_Engineer.ipynb`

This notebook focuses on preparing the dataset for machine learning.

Main tasks include:

* Installing and importing required libraries
* Collecting animal images using `icrawler`
* Organising images by class
* Converting images to RGB
* Resizing images to 224 × 224 pixels
* Removing/skipping invalid images
* Splitting the dataset into training, validation and testing sets
* Generating a dataset summary CSV

### Technologies

* Python
* Pandas
* NumPy
* Pillow
* Scikit-learn
* tqdm
* icrawler

## Notebook 2 — Data Science

`Notebook_2_Data_Scientist.ipynb`

This notebook focuses on developing and evaluating deep learning models.

Main tasks include:

* Loading the prepared dataset
* Data augmentation
* Building CNN models using transfer learning
* Training ResNet50, DenseNet121 and MobileNetV3
* Fine-tuning pretrained models
* Monitoring validation performance
* Calculating mean Average Precision (mAP)
* Comparing model performance
* Saving trained models and training history

### Technologies

* Python
* TensorFlow / Keras
* NumPy
* Pandas
* Scikit-learn
* Matplotlib

## Notebook 3 — Data Analysis

`Notebook_3_Data_Analyst.ipynb`

This notebook focuses on analysing the results produced during the machine learning workflow and comparing model performance.

## Key Skills Demonstrated

This project demonstrates practical experience with:

* Data preprocessing
* Dataset preparation
* Image classification
* Computer Vision
* Convolutional Neural Networks (CNN)
* Transfer Learning
* Model Fine-Tuning
* Data Augmentation
* Model Evaluation
* Mean Average Precision (mAP)
* Python programming
* TensorFlow / Keras
* Pandas
* NumPy
* Scikit-learn
* Data analysis

## Learning Outcomes

Through this project, I gained practical experience in developing an end-to-end machine learning workflow, including preparing image datasets, training deep learning models, evaluating model performance and comparing different architectures.

## Future Improvements

Possible improvements include:

* Increasing the size and diversity of the dataset
* Improving class balance
* Applying additional data augmentation techniques
* Performing more extensive hyperparameter tuning
* Improving model generalisation
* Adding confusion matrix and per-class performance analysis
* Deploying the best-performing model as a web or mobile application

## Author

**Khairulamirin Bin Shanon**

Bachelor of Information Technology (Hons.) in Software Engineering
Universiti Kuala Lumpur (UniKL MIIT)

GitHub: https://github.com/Ayen790
