# Gender-and-Age-Dectation

# 🧑‍🤝‍🧑 Age & Gender Detection

This project implements a deep learning–based system to **detect faces and predict age & gender** from images or webcam input using **OpenCV DNN** and pre-trained models.

## 🚀 Features

* Face detection using OpenCV DNN
* Age prediction (range categories: e.g., 0–2, 4–6, 8–12, etc.)
* Gender prediction (Male/Female)
* Works with **images, video files, or webcam**
* Pre-trained models for fast and accurate results

## 🛠️ Tech Stack

* Python
* OpenCV
* Pre-trained Caffe models (for face, age & gender)

## 📂 Project Structure

```
├── Gender_and_Age.ipynb   # Jupyter notebook implementation
├── modelNweight.zip       # Pre-trained model & weights (downloaded at runtime)
├── examples/              # Example input/output images (optional)
└── README.md              # Project documentation
```

## 📦 Installation

```bash
git clone https://github.com/yourusername/age_and_gender_detection.git
cd age_and_gender_detection
pip install -r requirements.txt
```

## ▶️ Usage

Run the notebook:

```bash
jupyter notebook Gender_and_Age.ipynb
```

Or run in Google Colab (recommended for quick start).

## 🎯 Output Example

* Input: An image with faces
* Output: Bounding box around face + predicted age range + gender label

## 📜 Credits

* Pre-trained models from OpenCV community
* Inspired by real-time face analysis projects

---
