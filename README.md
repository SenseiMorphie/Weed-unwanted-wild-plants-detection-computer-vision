This project implements an object detection model using the YOLO (You Only Look Once) algorithm to identify and classify weeds in agricultural fields. The goal is to support precision farming by enabling automated weed detection, reducing manual effort, and improving crop yield.

The model is trained on labeled image data and can detect weeds in real-time or from static images, making it suitable for integration with smart farming systems and agricultural robotics.
 🚀 Features

Real-time weed detection using YOLO

High accuracy object detection

Supports image and video input

Easy-to-train and customizable dataset

Scalable for different crop environments

🧠 Technologies Used

Python

YOLO (v5/v8 depending on your implementation)

OpenCV

NumPy

PyTorch

├── weed_yolo.ipynb       # Main notebook for training & testing
├── data/                 # Dataset (images + labels)
├── models/               # Saved model weights
├── results/              # Output predictions
└── README.md             # Project documentation
