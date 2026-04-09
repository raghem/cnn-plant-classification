# 🌱 Plant Seedling Classification (CNN)

## 📌 Overview
This project builds a Convolutional Neural Network (CNN) to classify 12 species of plant seedlings using image data. The goal is to automate plant identification and demonstrate how deep learning can assist in real-world classification tasks.

---

## ❓ Problem Statement
Can a neural network accurately identify plant seedling species from images?

---

## 🎯 Objective
- Classify 12 plant species using image data  
- Evaluate model performance using accuracy and confusion matrix  
- Reduce overfitting and improve generalization  

---

## 🧠 Model Architecture
- 2 Convolutional Layers (Conv2D)
- 2 MaxPooling Layers
- Flatten Layer
- Dense Layer (128 units)
- Dropout Layer (50%)
- Output Layer (Softmax – 12 classes)

---

## ⚙️ Techniques Used
- Data augmentation (rotation, zoom, shift, flip)
- Image normalization (pixel scaling 0–1)
- One-hot encoding for labels
- Class weighting to address imbalance
- Early stopping to prevent overfitting

---

## 📊 Results
- Test Accuracy: **~68%**
- Strong performance across 10 of 12 classes  
- Misclassification observed between visually similar species  

---

## 📈 Evaluation
- Confusion matrix used to analyze prediction accuracy  
- Training vs validation loss used to monitor overfitting  

---

## 💡 Business Impact
This model demonstrates how image classification can:
- Automate plant identification  
- Save time for botanists  
- Improve efficiency in agricultural or research settings  

---

## 🛠️ Tools & Technologies
- Python  
- TensorFlow / Keras  
- NumPy  
- Matplotlib  

---

## 📁 Project Structure
```
cnn-plant-classification/
├── notebooks/
│   └── plant_classifier_cnn.ipynb
├── README.md
├── requirements.txt
```

---

## 🚀 Future Improvements
- Improve accuracy with more balanced data  
- Add transfer learning (e.g., ResNet, MobileNet)  
- Deploy model as an API  

---

## 👤 Author
**Raghe Mahamud**  
- GitHub: https://github.com/raghem  
- LinkedIn: https://www.linkedin.com/in/raghe-mahamud-88985a323/