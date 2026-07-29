# Hand Gesture Recognition using Support Vector Machine (SVM)

## 📌 Project Overview

This project was developed as **Task 4** of my **Machine Learning Internship at SkillCraft Technology**.

The objective of this project is to develop a hand gesture recognition model capable of accurately classifying different hand gestures from image data. The model enables gesture-based human-computer interaction by recognizing predefined hand gestures.

---

## 🎯 Objective

Develop a machine learning model that accurately identifies and classifies different hand gestures using image data.

---

## 🗂️ Dataset

**Dataset:** LeapGestRecog

The dataset contains:

* 20,000 hand gesture images
* 10 different gesture classes
* Images collected from 10 different individuals

Gesture Classes:

* Palm
* L
* Fist
* Fist Moved
* Thumb
* Index
* OK
* Palm Moved
* C
* Down


## 🛠️ Technologies Used

* Python
* OpenCV
* NumPy
* Matplotlib
* Scikit-learn
* Jupyter Notebook


## 🔄 Workflow

1. Import required libraries.
2. Load the LeapGestRecog dataset.
3. Read gesture images and labels.
4. Resize images to 64 × 64 pixels.
5. Convert images to grayscale.
6. Normalize pixel values.
7. Flatten images into feature vectors.
8. Split the dataset into training and testing sets.
9. Train a Support Vector Machine (SVM) classifier.
10. Evaluate the model using Accuracy, Confusion Matrix, and Classification Report.
11. Save the trained model using Joblib.
12. Reload the saved model and verify predictions.


## 📊 Model Performance

* Model: Support Vector Machine (SVM)
* Training/Test Split: 80:20
* Accuracy: **100%**

Evaluation Metrics:

* Accuracy Score
* Confusion Matrix
* Classification Report


## 📈 Visualizations

* Accuracy Bar Graph
* Confusion Matrix


## 💾 Model Saving

The trained model is saved as:

`hand_gesture_model.pkl`

This allows future predictions without retraining.


## 📂 Project Structure
Task4/
│── Hand_Gesture_Recognition.ipynb
│── hand_gesture_model.pkl
│── README.md
│── LeapGestRecog
## 🚀 Conclusion

This project demonstrates how Support Vector Machines (SVMs) can effectively classify hand gestures from image data after appropriate preprocessing. The model achieved excellent performance on the LeapGestRecog dataset, making it suitable for gesture recognition applications and showcasing practical image classification techniques.


Developed as part of the **Machine Learning Internship at SkillCraft Technology**.
