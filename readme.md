# 🔩 Mechanical Parts Detection Using YOLOv8

An AI-powered industrial component detection system developed using **YOLOv8 (You Only Look Once)** and computer vision techniques. The project aims to automatically identify, locate, and count different mechanical components from images.

The system detects four types of industrial components:

- Bolt
- Nut
- Washer
- Locating Pin

The project uses synthetic images and an object detection approach to recognize multiple mechanical components in a single image. It covers the complete deep learning pipeline, including dataset preparation, image annotation, preprocessing, model training, evaluation, and prediction.

---

## 📌 1. Project Overview

In industrial environments, identifying and counting mechanical components manually can be time-consuming, especially when images contain multiple components.

This project addresses this problem by developing an automated object detection system using YOLOv8.

The trained model analyzes an input image, identifies the mechanical components, locates them using bounding boxes, and predicts their respective classes.

The system can detect multiple components in a single image and generate visualized predictions.

### 🎯 Project Objectives

- Automate the identification of mechanical components.
- Detect multiple objects within a single image.
- Locate components using bounding boxes.
- Classify different types of mechanical parts.
- Count the detected components based on their predicted classes.
- Evaluate model performance using object detection metrics and exact-match evaluation.

---

## ⚙️ 2. Features

- **Multi-Class Object Detection:** Detects four different mechanical component classes.
- **YOLOv8 Model:** Uses the Ultralytics YOLOv8 object detection framework.
- **Dataset Preparation:** Handles image datasets and annotations.
- **Data Preprocessing:** Prepares images and annotations for model training.
- **Train-Validation Split:** Separates data for model training and validation.
- **Object Localization:** Identifies the location of each component using bounding boxes.
- **Multi-Object Detection:** Detects multiple components in the same image.
- **Prediction Visualization:** Displays detected objects with bounding boxes and class labels.
- **Component Counting:** Supports counting detected components by class.
- **Model Evaluation:** Evaluates predictions against the expected results.
- **Google Colab Implementation:** Uses Google Colab for model development and execution.

---

## 🧠 3. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| YOLOv8 | Object detection model |
| Ultralytics | YOLO model implementation and training |
| OpenCV | Image processing and computer vision |
| NumPy | Numerical operations and array processing |
| Pandas | Dataset and annotation handling |
| Matplotlib | Data visualization and prediction display |
| Google Colab | Model development and training environment |

---

## 🔍 4. Mechanical Components Detected

The system is designed to identify four categories of mechanical components.

| Component | Description |
|---|---|
| Bolt | A threaded fastener used to join mechanical parts. |
| Nut | A component with internal threads used with bolts. |
| Washer | A thin component placed around a bolt or screw. |
| Locating Pin | A component used to align and position mechanical parts. |

The model predicts the class and location of each detected component.

---

## 🏗️ 5. System Architecture and Workflow

The project follows a complete object detection pipeline.

### Project Workflow

1. Dataset Loading
2. Data Preprocessing
3. Image Annotation Preparation
4. Train-Validation Dataset Splitting
5. YOLOv8 Model Initialization
6. Model Training
7. Model Evaluation
8. Object Detection and Prediction
9. Prediction Visualization
10. Result Analysis

### Workflow Explanation

**Step 1: Dataset Loading**

The synthetic mechanical component image dataset is loaded into the Google Colab environment.

**Step 2: Data Preprocessing**

The images and corresponding annotations are prepared for the object detection model.

**Step 3: Annotation Preparation**

The component locations and their corresponding class labels are represented using bounding box annotations.

**Step 4: Dataset Splitting**

The dataset is divided into training and validation subsets to train and evaluate the model.

**Step 5: Model Initialization**

The YOLOv8 object detection model is initialized using the Ultralytics framework.

**Step 6: Model Training**

The model learns to recognize different mechanical components by processing the training images and their annotations.

**Step 7: Model Evaluation**

The trained model is evaluated using validation data to understand its detection performance.

**Step 8: Prediction**

New images are provided to the trained model to identify and locate mechanical components.

**Step 9: Visualization**

The predicted components are displayed with bounding boxes and their corresponding class labels.

**Step 10: Result Analysis**

The predictions are analyzed to understand the model's detection performance and counting results.

---

## 🤖 6. YOLOv8 – Object Detection Model

YOLOv8 stands for **You Only Look Once Version 8**.

It is a real-time object detection model developed by Ultralytics.

Unlike image classification, which predicts the overall class of an image, object detection identifies individual objects and their locations.

### Why YOLOv8?

YOLOv8 was selected because:

- It supports multiple object detection classes.
- It can detect multiple objects in a single image.
- It predicts object locations using bounding boxes.
- It provides class predictions and confidence scores.
- It supports model training, validation, and inference through the Ultralytics framework.

### How YOLOv8 Works

1. The input image is provided to the model.
2. The image passes through the neural network.
3. The model extracts important visual features.
4. It predicts bounding boxes around detected objects.
5. It predicts the class of each detected object.
6. Confidence scores are generated for the predictions.
7. Non-Maximum Suppression (NMS) helps remove duplicate overlapping detections.
8. The final detections are displayed.

### Important Object Detection Terms

**Bounding Box:** A rectangular box that identifies the location of an object in an image.

**Class Label:** The category assigned to a detected object, such as bolt, nut, washer, or locating pin.

**Confidence Score:** A numerical score representing the model's confidence in a prediction.

**Intersection over Union (IoU):** Measures the overlap between a predicted bounding box and the ground-truth bounding box.

**Non-Maximum Suppression (NMS):** Removes duplicate overlapping predictions and keeps the most suitable detection.

**Inference:** The process of using a trained model to make predictions on new images.

---

## 📊 7. Dataset Preparation

The project uses synthetic images of mechanical components.

The dataset preparation process includes:

- Loading the image dataset.
- Organizing the image and annotation files.
- Preparing object detection annotations.
- Mapping component labels to their respective classes.
- Splitting the dataset into training and validation subsets.
- Preparing the dataset for YOLOv8 training.

### Dataset Classes

The model is designed to detect the following four classes:

```text
0 - Bolt
1 - Nut
2 - Washer
3 - Locating Pin
```

Note: The numeric class IDs must match the actual class mapping in the dataset configuration.

### Dataset Annotation

Object detection requires annotations that describe the location and category of each object.

YOLO format annotations generally contain:

```text
class_id x_center y_center width height
```

The bounding box coordinates are normalized relative to the image dimensions.

---

## 📂 8. Project Structure

The current GitHub repository is organized as follows:

```text
Mechanical-Parts-Detection/
│
├── Notebook.ipynb
│
├── readme.md
│
└── requirements.txt
```

### File Description

| File | Description |
|---|---|
| `Notebook.ipynb` | Contains the complete Google Colab/Jupyter implementation, including dataset preparation, training, evaluation, and predictions. |
| `readme.md` | Contains project documentation and setup instructions. |
| `requirements.txt` | Contains the Python dependencies required for the project. |

### Main Notebook Sections

The notebook implements the following stages:

- Dataset loading
- Data preprocessing
- Annotation handling
- Dataset splitting
- YOLOv8 model training
- Model evaluation
- Prediction generation
- Result visualization and analysis

---

## 💻 9. Installation and Setup

The project can be executed using Google Colab or a local Jupyter Notebook environment.

### Option 1: Google Colab (Recommended)

**Step 1: Open the GitHub Repository**

Visit:

https://github.com/Newshika28/Mechanical-Parts-Detection

**Step 2: Open the Notebook**

Open `Notebook.ipynb`.

**Step 3: Open in Google Colab**

Upload the notebook to Google Colab or open it through the available GitHub integration.

**Step 4: Enable GPU**

For GPU-based training:

1. Open Runtime.
2. Select Change runtime type.
3. Choose T4 GPU when available.
4. Save the settings.

**Step 5: Install Dependencies**

Run the following command in a notebook cell:

```python
!pip install -r requirements.txt
```

**Step 6: Load the Dataset**

Upload or mount the dataset in Google Colab and configure the dataset path according to the notebook.

**Step 7: Execute the Notebook**

Run the notebook cells sequentially to perform preprocessing, training, evaluation, and prediction.

### Option 2: Local Environment

Clone the repository:

```bash
git clone https://github.com/Newshika28/Mechanical-Parts-Detection.git
```

Navigate to the project folder:

```bash
cd Mechanical-Parts-Detection
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux/macOS:**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook Notebook.ipynb
```

Execute the notebook cells in the required order.

---

## 📦 10. Requirements

The project uses the following Python libraries:

```text
ultralytics
opencv-python
pandas
numpy
```

These dependencies are listed in `requirements.txt`.

To install them:

```bash
pip install -r requirements.txt
```

Matplotlib is also used in the documented visualization workflow where required.

---

## 📈 11. Model Evaluation

The trained YOLOv8 model is evaluated using validation data and prediction results.

Important object detection evaluation metrics include:

### Precision

Precision measures how many of the objects predicted by the model are actually correct.

### Recall

Recall measures how many of the actual objects are successfully detected by the model.

### Mean Average Precision (mAP)

mAP measures object detection performance across classes and confidence thresholds.

### Intersection over Union (IoU)

IoU measures the overlap between the predicted bounding box and the actual bounding box.

### Exact-Match Evaluation

Exact-match evaluation checks whether the predicted component classes and their counts match the expected ground-truth results for an image.

This is useful when the application requires correct identification and counting of all components in an image.

---

## 🎯 12. Final Result

The project implements an industrial component detection system using YOLOv8.

The trained model identifies and localizes mechanical components in images by generating bounding box predictions and class labels.

The system focuses on detecting:

- Bolts
- Nuts
- Washers
- Locating Pins

It demonstrates how deep learning and computer vision can be applied to automate industrial component recognition and counting tasks.

---

## 🚀 13. Future Improvements

The project can be extended with the following improvements:

- Real-time mechanical component detection using a webcam.
- Integration with an industrial camera.
- Development of a web-based detection application.
- Deployment on edge devices.
- Model optimization for faster inference.
- Improved detection under different lighting conditions.
- Support for additional mechanical component classes.
- Integration with automated industrial inspection systems.
- Automated component counting and inventory management.
- Improved model performance using additional training data.

---

## 🏭 14. Real-World Applications

This project can be extended for applications such as:

- Industrial quality inspection.
- Automated mechanical component counting.
- Manufacturing process monitoring.
- Component identification in assembly lines.
- Inventory management.
- Industrial automation and robotics.

---

## 👩‍💻 15. Author

**Newshika S K**

B.Tech – Artificial Intelligence and Data Science

Kumaraguru College of Technology

---

## 🔗 16. GitHub Repository

[Mechanical Parts Detection – GitHub Repository](https://github.com/Newshika28/Mechanical-Parts-Detection)

---

## 📜 17. License

This project is developed for educational, learning, and demonstration purposes.
