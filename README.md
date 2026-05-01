Object Detection using TensorFlow & OpenCV

This project implements a custom object detection system using TensorFlow Object Detection API and OpenCV. The model is trained on user-collected images and is capable of detecting hand gestures such as thumbs up, thumbs down, thank you, and live long.

 Features

- Custom dataset collection using webcam
- Image labeling using LabelImg
- Training using TensorFlow Object Detection API
- Real-time object detection
- Uses pre-trained SSD MobileNet model for transfer learning



Technologies Used

- Python
- OpenCV
- TensorFlow Object Detection API
- LabelImg (for annotation)

 Project Workflow

1. Image Collection
- Images are captured using OpenCV and stored in labeled folders
- Classes used:
  - thumbsup
  - thumbsdown
  - thankyou
  - livelong

2. Image Labeling
- LabelImg tool is used to annotate images
- Bounding boxes are created for each object
- Annotations are saved in XML format

3. Dataset Preparation
- Images are divided into:
  - Training set
  - Testing set

4. Model Setup
- Pre-trained model:
  SSD MobileNet V2 (TensorFlow Model Zoo)

5. Model Training
- Custom dataset used for training
- Transfer learning applied
- Model checkpoints generated

6. Detection
- Real-time detection using OpenCV
- Bounding boxes drawn on detected objects

---

Installation

pip install opencv-python tensorflow lxml pyqt5

---

How to Run

1. Run image collection notebook
2. Label images using LabelImg
3. Prepare dataset
4. Train model
5. Run detection notebook

---

Folder Structure

Tensorflow/
│
├── workspace/
│   ├── images/
│   ├── annotations/
│   └── models/
├── scripts/
├── models/
└── labelimg/

---

Key Learnings

- Object detection pipeline
- TensorFlow Object Detection API
- Dataset collection & annotation
- Real-time detection using OpenCV

---

Author

Ajay Basumatary
