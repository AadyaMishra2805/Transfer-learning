# Transfer-learning
Cats vs Dogs Image Classification using Transfer Learning

A Deep Learning project that uses Transfer Learning with MobileNetV2 to classify images of cats and dogs with high accuracy using TensorFlow/Keras.

This project demonstrates:

Pre-trained CNN architectures
Feature Extraction
Fine-Tuning
Image Classification
Model Evaluation
Prediction on custom images
📌 Project Overview

Training deep neural networks from scratch requires:

Huge datasets
High computational power
Long training time

To solve this problem, this project uses:

Transfer Learning

A pre-trained model (MobileNetV2) trained on the ImageNet dataset is reused and fine-tuned for a custom Cats vs Dogs classification task.

🚀 Features

✅ Transfer Learning using MobileNetV2
✅ Feature Extraction
✅ Fine-Tuning
✅ Binary Image Classification
✅ TensorFlow/Keras Implementation
✅ Model Evaluation
✅ Accuracy Visualization
✅ Prediction on Custom Images
✅ Industry-Level Workflow
✅ Beginner Friendly

🧠 Concepts Covered

This project covers important Deep Learning concepts including:

Convolutional Neural Networks (CNNs)
Transfer Learning
Pre-trained Models
Feature Extraction
Fine-Tuning
Binary Classification
Overfitting
Data Augmentation
Model Evaluation
Accuracy Analysis
🛠️ Technologies Used
Technology	Purpose
Python	Programming Language
TensorFlow	Deep Learning Framework
Keras	High-level Neural Network API
NumPy	Numerical Operations
Matplotlib	Visualization
MobileNetV2	Pre-trained CNN Model
📂 Project Structure
Cats-and-Dogs/
│
├── dataset/
│   ├── train/
│   │   ├── cats/
│   │   └── dogs/
│   │
│   └── validation/
│       ├── cats/
│       └── dogs/
│
├── model.ipynb
├── sample.png
├── cats_vs_dogs_transfer_learning.h5
└── README.md
📥 Dataset

Dataset used:

Cats vs Dogs Dataset

Kaggle Link:

Cats vs Dogs Dataset

⚙️ Installation
Step 1 — Clone Repository
git clone https://github.com/your-username/cats-vs-dogs-transfer-learning.git
Step 2 — Open Project Folder
cd cats-vs-dogs-transfer-learning
Step 3 — Install Dependencies
pip install tensorflow numpy matplotlib
▶️ Running the Project

Open Jupyter Notebook or VS Code Notebook:

jupyter notebook

Run:

model.ipynb
🧹 Data Preprocessing

Images are resized to:

224 × 224

Batch size used:

32

Dataset loading uses:

tf.keras.preprocessing.image_dataset_from_directory()
🏗️ Model Architecture

This project uses:

MobileNetV2

A lightweight CNN architecture developed by:
Google

Why MobileNetV2?

✅ Fast training
✅ Lightweight
✅ Excellent transfer learning performance
✅ Low computational cost
✅ Works efficiently on CPU

🔄 Transfer Learning Workflow
Image Dataset
      ↓
Pre-trained MobileNetV2
      ↓
Feature Extraction
      ↓
Custom Dense Layer
      ↓
Training
      ↓
Fine-Tuning
      ↓
Improved Accuracy
🧠 Feature Extraction

Initially:

all pretrained layers are frozen
only classifier layers are trained
base_model.trainable = False

This helps:

faster training
lower overfitting
better stability
🚀 Fine-Tuning

Later:

upper CNN layers are unfrozen
model is retrained with low learning rate
base_model.trainable = True

Fine-tuning improves:

task-specific learning
overall accuracy
📊 Model Compilation
model.compile(
    optimizer='adam',
    loss='binary_crossentropy',
    metrics=['accuracy']
)
📈 Training

The model is trained using:

model.fit()

Training includes:

training dataset
validation dataset
accuracy tracking
📉 Evaluation Metrics

The following metrics are used:

Metric	Purpose
Accuracy	Overall correctness
Loss	Prediction error
Validation Accuracy	Generalization performance
📷 Prediction on Custom Images

The trained model can predict:

Cat
Dog

on completely unseen images.

Example:

if prediction[0][0] > 0.5:
    print("Dog")
else:
    print("Cat")
💾 Model Saving

The trained model is saved as:

cats_vs_dogs_transfer_learning.h5

This model can later be:

deployed
reused
integrated into applications
📊 Expected Results
Stage	Accuracy
Feature Extraction	90% – 95%
Fine-Tuning	95% – 98%
⚠️ Challenges Faced

During development:

Dataset path issues
File loading errors
Relative vs absolute paths
Image format mismatches

These were resolved through:

correct folder structuring
proper image loading
debugging dataset paths
🧪 Industry Applications

Transfer Learning is widely used in:

Industry	Application
Healthcare	Disease Detection
Agriculture	Plant Disease Classification
Retail	Product Recognition
Security	Face Recognition
Manufacturing	Defect Detection
Automotive	Object Detection
🎯 Learning Outcomes

After completing this project, I learned:

✅ Transfer Learning
✅ Pre-trained CNN Models
✅ MobileNetV2 Architecture
✅ Feature Extraction
✅ Fine-Tuning
✅ Image Classification
✅ TensorFlow/Keras Workflow
✅ Model Evaluation
✅ Prediction Systems
✅ Deep Learning Best Practices

❓ Important Interview Questions
What is Transfer Learning?

Transfer learning is a technique where a pre-trained model trained on a large dataset is reused for a related task.

Why use MobileNetV2?

Because it is:

lightweight
fast
computationally efficient
ideal for transfer learning
Why freeze layers initially?

To preserve learned pretrained features and reduce training time.

What is Fine-Tuning?

Fine-tuning means retraining upper layers of a pretrained model to improve task-specific accuracy.

Why use a low learning rate during fine-tuning?

To avoid destroying pretrained weights.

🔮 Future Improvements

Possible future enhancements:

Multi-class classification
Real-time webcam prediction
Streamlit web app deployment
Flask API integration
Model optimization
GPU training
Docker deployment
🙌 Conclusion

This project successfully demonstrates how Transfer Learning can build highly accurate image classification systems with limited data and reduced training time.

Using MobileNetV2 with TensorFlow/Keras provided:

fast training
excellent performance
practical industry-level understanding

This project serves as a strong foundation for advanced Computer Vision and Deep Learning applications.

👨‍💻 Author

Aadya Mishra

Machine Learning & AI Enthusiast 🚀
