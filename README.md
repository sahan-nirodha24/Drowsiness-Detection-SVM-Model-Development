# Driver Drowsiness Detection System (SVM)

A real-time driver drowsiness detection system using Machine Learning and Computer Vision. This project utilizes a **Support Vector Machine (SVM)** classifier with **HOG (Histogram of Oriented Gradients)** features to detect whether a driver's eyes are closed (drowsy) or open (active).

## 📂 Project Structure

-   **`Drowsiness_Detection_SVM.ipynb`**: The main notebook covering Exploratory Data Analysis (EDA), Feature Extraction (HOG + LBP), Model Training, and Evaluation.
-   **`drowsiness_app.py`**: A real-time application that accesses the webcam, detects faces, extracts features, and predicts drowsiness using the trained SVM model.
-   **`split_dataset.py`**: Utility script to split the raw dataset into Train, Validation, and Test sets.
-   **`dataset_split/`**: Directory containing the organized image dataset.
-   **`svm_model.pkl`**: The trained SVM classifier saved for inference.
-   **`hog_parameters.pkl`**: Saved parameters ensuring feature extraction is consistent between training and inference.
-   **`label_encoder.pkl`**: Encodes class labels (e.g., 'drowsy' -> 0, 'non_drowsy' -> 1).

## 🚀 Features

-   **Machine Learning Based**: Uses a robust SVM classifier with an RBF kernel.
-   **Feature Engineering**: Implements HOG for shape detection and LBP for texture analysis.
-   **Real-Time Alerts**:
    -   **Visual**: Displays a Red/Green bounding box with probability scores.
    -   **Audio**: Issues a "Wake up!" voice command and beep sound when drowsiness is detected.
-   **Hybrid Logic**: Combines model predictions with geometric eye tracking for reduced false positives.

## 🛠️ Installation

Ensure you have Python installed. Install the necessary dependencies:

```bash
pip install opencv-python scikit-learn scikit-image joblib pyttsx3 numpy matplotlib
```

## ⚡ Usage Guide

### 1. Prepare Data
Run the splitter script to organize your raw images:
```bash
python split_dataset.py
```

### 2. Train the Model
Open **`Drowsiness_Detection_SVM.ipynb`** in Jupyter Notebook or VS Code. Run all cells to:
1.  Load and visualize the dataset.
2.  Extract HOG and LBP features.
3.  Train the SVM model.
4.  Evaluate accuracy and save the model artifacts (`.pkl` files).

### 3. Run the Application
Execute the Python script to start the real-time detection:
```bash
python drowsiness_app.py
```
-   The webcam feed will open.
-   **Active**: Green box around the face.
-   **Drowsy**: Red box, followed by an audio alarm if the state persists.
-   Press **`q`** to exit.

## ⚙️ Configuration
You can tweak settings in `drowsiness_app.py`:
-   `ALARM_FRAMES`: Adjust how quickly the alarm triggers (sensitivity).
-   `Use_SVM`: Ensure this flag is set to `True`.

## 📝 Credits
Developed for Advanced Driver Safety Systems using Scikit-Learn and OpenCV.
