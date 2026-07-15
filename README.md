# Invoice Logo Classification

A real-world Computer Vision project that automatically classifies invoices based on company logos using Deep Learning. The project demonstrates how image classification can be integrated into document processing and automation workflows.

---

## 🚀 Features

- Automatic invoice logo classification
- Image preprocessing and dataset preparation
- Object detection dataset generation
- Deep Learning model using TensorFlow/Keras
- Prediction on unseen invoice images
- Easy-to-use Python implementation

---

## 📂 Project Structure

```text
invoice-logo-classification/
│── create_object_detection_dataset.py   # Generate and prepare the dataset
│── main.py                              # Training & inference
│── util.py                              # Helper functions
│── requirements.txt                     # Project dependencies
│── README.md
└── LICENSE.md
```

---

## 🛠️ Technologies

- Python
- TensorFlow 2.3.1
- Keras 2.4.3
- OpenCV
- Pillow
- Matplotlib

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/invoice-logo-classification.git
cd invoice-logo-classification
```

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## 📋 Requirements

```text
tensorflow==2.3.1
Keras==2.4.3
Pillow==9.3.0
opencv-python==4.6.0.66
matplotlib==3.2.0
```

---

## 📊 Dataset

The project uses an **Invoice Object Detection Dataset** containing invoice images with company logos.

The dataset is processed using:

```bash
python create_object_detection_dataset.py
```

After preprocessing, the images are ready for training and evaluation.

> **Note:** The dataset is not included in this repository due to licensing restrictions.

---

## ▶️ Usage

### Train the model

```bash
python main.py
```

---

## 💡 Applications

- Invoice Processing
- Intelligent Document Processing (IDP)
- OCR Pipelines
- Financial Document Classification
- Business Automation

---

## 📈 Future Improvements

- Support more invoice templates
- Use Transfer Learning (EfficientNet / ResNet)
- Deploy as a REST API
- Build a web interface for predictions

---

## 👨‍💻 Author

**Hussein Waleed**

AI Engineer | Machine Learning | Computer Vision | NLP

GitHub: https://github.com/HusseinWaleed1

LinkedIn: https://linkedin.com/in/husseinwaleed1

---
## ⭐ If you found this project useful, don't forget to give it a star!
