
# Computer Vision Exploration Project

**Exploring Computer Vision through experimentation, implementation, and continuous learning.**

A collection of computer vision experiments, practical implementations, and research explorations covering image processing, object detection, video analytics, depth estimation, segmentation, tracking, and more.

This repository represents 3+ years of hands-on exploration in Computer Vision — learning different approaches, experimenting with deep learning models, and translating ideas into working implementations.

🔗 **Repository:** [ComputerVision-Exploration-Project](https://github.com/VK-Ant/ComputerVision-Exploration-Project)

---

## Areas of Exploration

| Area | Technologies / Approaches |
|---|---|
| Object Detection | YOLOv8, YOLOv11, DINOv2 |
| Object Tracking | YOLO-based tracking and video analytics |
| Depth Estimation | MiDaS, DINOv2 |
| Image Segmentation | DINOv2, instance segmentation |
| Video Analytics | Object counting, speed and distance estimation |
| Optical Character Recognition | EasyOCR |
| Face Analysis | MediaPipe, Face Mesh, Head Pose Estimation |
| Image Processing | OpenCV |
| Dataset Preparation | YOLO Auto-Annotation, XML Annotation |
| Geospatial Analytics | GeoPy, Folium |
| Model Optimization | Performance measurement and optimization techniques |

## Projects & Implementations

### 1. Video Analytics – Object Counting, Speed & Distance Estimation

Video analytics experiments involving user-defined object selection, object detection, counting, speed estimation, and distance measurement.

- User-defined object selection for targeted analytics.
- Object counting and tracking.
- Speed and distance estimation.
- Graph-based analytics and visualization.

**Notebook:** `VideoAnalytics_User_Input_SpecificObject_Analytics.ipynb`

### 2. Depth Estimation using MiDaS

Monocular depth estimation using the MiDaS deep learning model, with real-time visualization and FPS measurement.

![MiDaS Depth Estimation](https://github.com/VK-Ant/ComputerVision-Exploration-Project/assets/75832198/a029652f-a68d-4042-a51e-8a9b62353a63)

**Implementation:** `depth_m.py`

**Reference:** [MiDaS – Intel ISL](https://github.com/isl-org/MiDaS)

### 3. Depth Estimation & Segmentation using DINOv2

Exploring visual representations from DINOv2 for depth-related analysis and image segmentation.

![DINOv2 Exploration](https://github.com/VK-Ant/ComputerVision-Exploration-Project/assets/75832198/96919497-3077-49a8-b2ef-e5baa9425415)

**Implementation:** `depth_dinoV2.py`

### 4. Object Detection & Region-Based Counting using YOLOv8

Object detection and region-based counting, including counting objects crossing predefined regions in video streams.

![YOLOv8 Object Counting](https://github.com/VK-Ant/ComputerVision-Exploration-Project/assets/75832198/bda31933-ac9d-401d-8898-a223aaab3577)

**Implementation:** `yolov8_counter.py`

```bash
python yolov8_counter.py --source "co.mp4" --save-img --view-img
```

**Reference:** [Ultralytics Region Counter](https://github.com/ultralytics/ultralytics/tree/main/examples/YOLOv8-Region-Counter)

### 5. Optical Character Recognition using EasyOCR

Text extraction from images, covering single-line and multiple-line character recognition.

![OCR using EasyOCR](https://github.com/VK-Ant/ComputerVision-Exploration-Project/assets/75832198/5c4e5d12-3a34-4b11-9cbf-774e94d17728)

**Implementation:** `ocr.py`

### 6. Interactive Volume Control using OpenCV & MediaPipe

A computer vision-based volume control experiment using hand landmarks and finger-distance measurements.

![Hand Gesture Volume Control](https://github.com/VK-Ant/ComputerVision-Exploration-Project/assets/75832198/0656d13e-598f-4fa0-81cf-7954d107004e)

**Implementation:** `volume_control.py`

### 7. Face Mesh & Face Swap using MediaPipe

Exploring facial landmarks, face mesh detection, and interactive face-swapping effects.

Experiments include:
- Hulk and Joker face swap.
- Halloween-themed interactive face effects.
- Facial landmark detection and manipulation.

![Face Mesh Exploration](https://github.com/VK-Ant/ComputerVision-Exploration-Project/assets/75832198/a0cbb3c1-ecf3-4953-8621-b71743594869)

**Implementations:** `webcamFaceMeshExorcist.py` · `smoke.py`

**Reference:** [Google MediaPipe](https://developers.google.com/mediapipe)

### 8. Object Detection & Automatic Dataset Annotation

Experiments with YOLO-based object detection and automated dataset preparation.

- Detecting specific objects from images.
- Automatically extracting and organizing detected objects.
- Generating XML annotations for object detection datasets.

**Notebooks:**
- `Autolabel_Particular_object.ipynb`
- `AutoAnnotation_XML_Horse.ipynb`

### 9. Geospatial Distance Calculation using GeoPy & Folium

Calculating distances between geographical locations and visualizing them using interactive maps.

**Kaggle:** [GeoPy – Distance Calculation between Two Places](https://www.kaggle.com/code/venkatkumar001/geopy-folium-distancecalculationbetweentwoplace)

---

## Additional Explorations

Beyond the featured implementations, this repository contains other experiments and notebooks.

| Exploration | Implementation |
|---|---|
| 3D Object Detection | `3D_object_detection_mp.py` |
| Car Parking System | `Car Parking system/` |
| Glass Virtual Try-On | `Glass_Tryon/` |
| Head Estimation & Face Swap | `Head_estimation_faceswap/` |
| Lane Detection | `lane.py` |
| Traffic Light Detection & Classification | `trafficlight-detection-classification-tf.ipynb` |
| YOLOv11 Exploration | `yolov11_exploration.ipynb` |
| YOLOv8 Visual Exploration | `yolov8n_VisualExplore.ipynb` |
| Video Action & Object Detection | `VideoAction_ObjectDetection.ipynb` |
| Cow Detection & Tracking | `cow_tracking.ipynb` |
| Image Processing | `Image_processing_exploration.ipynb` |
| Model Optimization | `ModelOptimizationTechniques.ipynb` |
| Performance Measurement | `ModelOptimization_PerformanceMeasure.ipynb` |
| Instance Segmentation & Object Detection | `Instantsegmentation_uniqueObjectdetection_analytics.ipynb` |

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/VK-Ant/ComputerVision-Exploration-Project.git
cd ComputerVision-Exploration-Project
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run an Experiment

For example, to run the volume control implementation:

```bash
python volume_control.py
```

To run other experiments, refer to their respective Python scripts or Jupyter notebooks.

> **Note:** Individual experiments may require additional model weights, dependencies, or configuration. Refer to the corresponding implementation and original model documentation.

## Technologies

Python · OpenCV · PyTorch · MediaPipe · YOLO · DINOv2 · MiDaS · EasyOCR · GeoPy · Folium · Jupyter Notebook

## A Note on This Repository

Computer Vision is a field I have continuously explored through hands-on experimentation, implementation, and learning.

This repository brings together those explorations in one place — from fundamental image processing and traditional computer vision techniques to deep learning-based vision models and video analytics.

Not every experiment is intended to be a production-ready solution. Some are learning exercises, some are technical explorations, and others are practical implementations.

The goal has always been simple: **Understand how things work. Experiment with ideas. Build something meaningful.**

---

**Happy Exploring!** 🚀

[GitHub](https://github.com/VK-Ant) · [Portfolio](https://vk-ant.github.io/Venkatkumar)
