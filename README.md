# 👤 Face Detection Using OpenCV and Haar Cascade

## 📌 Project Overview

This project focuses on detecting human faces in images using **Python, OpenCV, and Haar Cascade Classifiers**.

The system processes input images, converts them into different formats, and identifies human faces using a pre-trained Haar Cascade XML classifier. Detected faces are highlighted with rectangular bounding boxes.

The project also explores eye detection and object detection using Haar Cascade classifiers.

## 🎯 Project Objectives

- Understand basic image processing using OpenCV.
- Read, display, and resize images.
- Convert images from BGR to RGB and grayscale.
- Detect multiple faces in a single image.
- Draw bounding boxes around detected faces.
- Understand Haar Cascade parameters.
- Reduce false-positive detections.
- Perform eye detection and experiment with other object detectors.

## 🛠️ Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| OpenCV (cv2) | Image processing and object detection |
| NumPy | Numerical operations |
| Matplotlib | Image visualization |
| Pandas | Data manipulation |
| Seaborn | Data visualization |
| dlib | Additional computer vision library imported in the notebook |

## 📚 Concepts Covered

### 1. Image Loading and Visualization
- Loading images using `cv2.imread()`.
- Displaying image dimensions using `.shape`.
- Printing pixel values.
- Visualizing images using Matplotlib.

### 2. Image Color Conversion

- BGR to RGB conversion.
- BGR to grayscale conversion.
- Understanding color channels.

### 3. Image Resizing

Resizing images to different dimensions for better processing and visualization.

Example:
```python
image = cv2.resize(image, (800, 600))
```

### 4. Haar Cascade Face Detection

The project uses the pre-trained Haar Cascade classifier:

`haarcascade_frontalface_default.xml`

Loading the classifier:

```python
face_detector = cv2.CascadeClassifier(
    'haarcascade_frontalface_default.xml'
)
```

Detecting faces:

```python
detections = face_detector.detectMultiScale(image_gray)
```

### 5. Face Detection with Bounding Boxes

The detected faces are highlighted using rectangular boxes.

```python
for (x, y, w, h) in detections:
    cv2.rectangle(
        image,
        (x, y),
        (x + w, y + h),
        (0, 255, 0),
        2
    )
```

### 6. Haar Cascade Parameters

The project explores different parameters to improve detection:

| Parameter | Description |
|---|---|
| scaleFactor | Controls image scaling between detection stages |
| minNeighbors | Determines how many neighboring detections are required to retain a detection |
| minSize | Defines the minimum object size |
| maxSize | Defines the maximum object size |

Example:

```python
detections = face_detector.detectMultiScale(
    image_gray,
    scaleFactor=1.2,
    minNeighbors=7,
    minSize=(20, 20),
    maxSize=(100, 100)
)
```

### 7. Eye Detection

The project also uses:

`haarcascade_eye.xml`

It detects eyes in images using a separate Haar Cascade classifier.

### 8. Additional Object Detection

The notebook also experiments with:
- Car detection using `cars.xml`.
- Clock detection using `clocks.xml`.

## ⚙️ Project Workflow

1. Import required Python libraries.
2. Load the input image.
3. Display image dimensions and pixel values.
4. Convert the image into RGB and grayscale formats.
5. Resize the image.
6. Load the Haar Cascade XML classifier.
7. Apply `detectMultiScale()` to identify faces.
8. Extract bounding-box coordinates.
9. Draw rectangles around detected faces.
10. Experiment with detection parameters.
11. Perform eye and additional object detection.

## 📂 Project Structure

```text
Face-Detection-Project/
│
├── Dataset/
│   ├── people1.jpg
│   ├── people2.jpg
│   ├── car.jpg
│   └── clock.jpg
│
├── Cascades/
│   ├── haarcascade_frontalface_default.xml
│   ├── haarcascade_eye.xml
│   ├── cars.xml
│   └── clocks.xml
│
├── Face-detection-project.ipynb
├── requirements.txt
└── README.md
```

## 💻 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Directory

```bash
cd Face-Detection-Project
```

### Step 3: Install Required Libraries

```bash
pip install opencv-python numpy pandas matplotlib seaborn dlib
```

Note: `dlib`, Pandas, and Seaborn are imported in the notebook but are not required for the core Haar Cascade face detection workflow.

### Step 4: Run the Project

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Open `Face-detection-project.ipynb` and execute the cells.

**Important:** Update the image and XML classifier file paths according to your local project directory.

## 📊 Results

The project successfully demonstrates:
- Detection of multiple faces in a single image.
- Face localization using bounding boxes.
- Detection using grayscale and color images.
- Parameter tuning to reduce false-positive detections.
- Eye detection using Haar Cascade.
- Experiments with car and clock detection.

For example, the notebook detected 6 faces in the `people1.jpg` image using the initial configuration.

## ⚠️ Limitations

- Haar Cascade can produce false-positive detections.
- Detection accuracy depends on lighting, image quality, and face orientation.
- Side-facing or partially covered faces may not be detected.
- This project does not identify individuals or recognize their identities.
- It uses traditional computer vision rather than deep learning.

## 🚀 Future Improvements

- Implement real-time face detection using a webcam.
- Add face recognition using face embeddings.
- Explore deep learning-based detection models such as YOLO and RetinaFace.
- Improve detection under different lighting conditions.
- Build a simple web interface using Flask or FastAPI.

## 👨‍💻 Author

**Yudhveer Sharma**

Aspiring Data Scientist | AI/ML Enthusiast

Skills: Python | Machine Learning | Computer Vision | OpenCV | Data Analysis

---

⭐ If you find this project useful, consider giving the repository a star!
