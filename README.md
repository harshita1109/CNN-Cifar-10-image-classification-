# 🖼️ CNN Object Classification on CIFAR-10 🚀

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Deep%20Learning-orange.svg)
![Keras](https://img.shields.io/badge/Keras-CNN-red.svg)
![Dataset](https://img.shields.io/badge/Dataset-CIFAR--10-brightgreen.svg)

---

## 📌 Project Overview

This project demonstrates **object classification using a Convolutional Neural Network (CNN)** built with **TensorFlow & Keras** on the **CIFAR-10 dataset**. The model learns spatial features from images and classifies them into one of 10 object categories.

---

## 🧠 About CIFAR-10 Dataset

📦 60,000 color images (32×32)
🧪 50,000 training images
🧾 10,000 test images
🏷️ 10 classes:

* ✈️ Airplane
* 🚗 Automobile
* 🐦 Bird
* 🐱 Cat
* 🦌 Deer
* 🐶 Dog
* 🐸 Frog
* 🐴 Horse
* 🚢 Ship
* 🚚 Truck

---

## 🚀 Key Features

✅ Image visualization with labels
✅ Convolution & MaxPooling layers
✅ ReLU & Softmax activations
✅ Training with validation split
✅ Accuracy visualization
✅ Random prediction display

---

## 🏗️ CNN Architecture

```
Input (32x32x3)
↓
Conv2D (32 filters, 3x3) + ReLU
↓
MaxPooling (2x2)
↓
Conv2D (64 filters, 3x3) + ReLU
↓
MaxPooling (2x2)
↓
Conv2D (32 filters, 3x3) + ReLU
↓
Flatten
↓
Dense (64) + ReLU
↓
Dense (10) + Softmax
```

---

## 🛠️ Tech Stack

🔹 Python
🔹 NumPy & Pandas
🔹 Matplotlib & Seaborn
🔹 TensorFlow & Keras

---

## ⚙️ Workflow

1️⃣ Load CIFAR-10 dataset
2️⃣ Visualize sample images
3️⃣ Build CNN architecture
4️⃣ Compile & train model
5️⃣ Plot accuracy curves
6️⃣ Evaluate & predict

---

## 📊 Results

✔️ Stable training accuracy
✔️ Effective multi-class classification
✔️ Visual comparison of predicted vs actual labels

---

## ▶️ How to Run

```bash
git clone https://github.com/your-username/cnn-cifar10-classification.git
cd cnn-cifar10-classification
python cnn_object_detection_(cifar).py
```

---

## 🔮 Future Enhancements

✨ Add data augmentation
✨ Improve accuracy with deeper CNN
✨ Use Batch Normalization
✨ Compare with ResNet / VGG

---

## 🤝 Contributing

Contributions are welcome! Fork the repository and submit a pull request.

---

## ⭐ Acknowledgements

* CIFAR-10 Dataset (Canadian Institute for Advanced Research)
* TensorFlow & Open Source Community

---

### 🌟 If you like this project, don’t forget to **star the repository**!
