# 🏠🌳 Indoor vs Outdoor Image Classification

This project builds a deep learning model to classify images as **Indoor** or **Outdoor** using the [IndoorOutdoorNet-20K Dataset](https://www.kaggle.com/datasets/prithivsakthiur/indooroutdoornet-20k).  

The model is trained using **TensorFlow/Keras** with **MobileNetV2 (transfer learning)** and achieves **98.6% accuracy** on the test dataset.  

---

## 📂 Dataset Structure

```
dataset/
│── train/
│ ├── indoor/
│ ├── outdoor/
│── test/
│ ├── indoor/
│ ├── outdoor/
```

- **Training set**: 16,000 images  
- **Test set**: 4,000 images (2,000 indoor + 2,000 outdoor)  

---

## 📊 Model Performance

### Training Progress

| Epoch | Training Accuracy | Validation Accuracy | Training Loss | Validation Loss |
|-------|------------------|---------------------|---------------|-----------------|
| 1     | 91.55%           | 98.15%              | 0.1980        | 0.0513          |
| 2     | 98.44%           | 98.58%              | 0.0484        | 0.0379          |
| 3     | 98.66%           | 98.50%              | 0.0414        | 0.0381          |
| 4     | 98.69%           | 98.70%              | 0.0369        | 0.0349          |
| 5     | 98.62%           | 98.60%              | 0.0363        | 0.0344          |

---

### ✅ Final Results
- **Test Accuracy**: **98.60%**  


---

## 📷 Screenshots & Visualizations

### 1️⃣ Training Curves  
![Training Curves](./screenshots/training_curves.png)

### 2️⃣ Classification Report  
![Classification Report](./screenshots/Classification_Report.png)

### 3️⃣ Random Predictions  
![Sample Predictions](./screenshots/img1.png)
![Sample Predictions](./screenshots/img2.png)
![Sample Predictions](./screenshots/img3.png)
![Sample Predictions](./screenshots/img4.png)


## 📦 Installation

Run the following command to install all required dependencies:

```bash
pip install tensorflow matplotlib scikit-learn numpy

