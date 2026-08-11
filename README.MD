# 🖼️ Image Segmentation Web Application

> **An end-to-end computer vision web application for K-Means image segmentation with a Flask REST API, interactive web interface, MLflow experiment tracking, model management, and automated evaluation metrics.**

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-REST%20API-black.svg)](https://flask.palletsprojects.com/)
[![Scikit--learn](https://img.shields.io/badge/Scikit--learn-K--Means-orange.svg)](https://scikit-learn.org/)
[![MLflow](https://img.shields.io/badge/MLflow-Experiment%20Tracking-blue.svg)](https://mlflow.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](#license)

---

## 📌 Overview

**Image Segmentation Web Application** is an end-to-end computer vision system that uses **K-Means clustering** to automatically partition an image into meaningful regions based on pixel similarity.

The application provides a complete workflow for image segmentation:

```text
Image Upload
     ↓
Preprocessing
     ↓
Pixel Feature Extraction
     ↓
K-Means Clustering
     ↓
Segmented Image
     ↓
Evaluation Metrics
     ↓
Visualization
     ↓
MLflow Experiment Tracking
```

The system combines a **Flask backend**, **interactive web UI**, **machine learning segmentation engine**, **model management**, and **MLflow tracking** into a single application.

---

## ✨ Key Features

### 🔹 K-Means Image Segmentation

* Segment images into configurable clusters.
* Supports **2–12 clusters**.
* Uses pixel-level similarity to identify image regions.
* Produces segmented image outputs and clustering metrics.

### 🔹 Interactive Web Interface

* Drag-and-drop image upload.
* Adjustable number of clusters.
* Preprocessing controls.
* Real-time segmentation results.
* Visualization of segmentation analysis.
* Extracted color palette visualization.

### 🔹 Automatic Optimal-K Detection

The application can evaluate multiple K values and determine an appropriate cluster count using clustering evaluation metrics.

Supported metrics include:

* Silhouette Score
* Davies-Bouldin Index
* Calinski-Harabasz Score
* Inertia

### 🔹 MLflow Experiment Tracking

Experiments can be tracked automatically using MLflow.

Tracked parameters include:

* Number of clusters
* Preprocessing method
* Image height
* Image width
* Total pixels

Tracked metrics include:

* Silhouette Score
* Davies-Bouldin Index
* Calinski-Harabasz Score
* Inertia

### 🔹 Model Management

The application supports:

* Saving trained models
* Loading saved models
* Listing available models
* Deleting saved models

### 🔹 Sample Images

Built-in sample images can be used to test the application without manually uploading an image.

### 🔹 Automated API Testing

The project includes API tests covering the major application endpoints and segmentation scenarios.

---

# 🏗️ System Architecture

```text
                    ┌─────────────────────┐
                    │      Web Client     │
                    │   HTML / CSS / JS   │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │    Flask REST API   │
                    │       app.py        │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼
       ┌─────────────┐  ┌──────────────┐  ┌──────────────┐
       │ Segmentation│  │ Model        │  │ MLflow       │
       │ Engine      │  │ Management   │  │ Tracking     │
       └──────┬──────┘  └──────────────┘  └──────────────┘
              │
              ▼
       ┌──────────────┐
       │ K-Means      │
       │ Clustering   │
       └──────┬───────┘
              │
              ▼
       ┌──────────────┐
       │ Segmented    │
       │ Image        │
       └──────────────┘
```

---

# 🧠 How K-Means Segmentation Works

The application treats image pixels as feature vectors and groups similar pixels into clusters.

The basic workflow is:

```text
Original Image
      ↓
Resize / Preprocess
      ↓
Convert Image to Pixel Features
      ↓
Initialize K Clusters
      ↓
Assign Pixels to Nearest Cluster
      ↓
Update Cluster Centers
      ↓
Repeat Until Convergence
      ↓
Generate Segmented Image
```

Each cluster represents a group of pixels with similar characteristics.

---

# 🛠️ Technology Stack

| Category             | Technology              |
| -------------------- | ----------------------- |
| Programming Language | Python                  |
| Backend              | Flask                   |
| Machine Learning     | Scikit-learn            |
| Algorithm            | K-Means Clustering      |
| Experiment Tracking  | MLflow                  |
| Frontend             | HTML / CSS / JavaScript |
| Model Serialization  | Joblib                  |
| API Testing          | Python Test Suite       |
| API Communication    | REST / JSON             |

---

# 📁 Project Structure

```text
image_segmentation_app/
│
├── app.py
├── segmentation_engine.py
├── requirements.txt
├── README.md
│
├── templates/
│   └── index.html
│
├── models/
│
├── uploads/
│
├── sample_images/
│
├── mlruns/
│
└── artifacts/
```

### Important directories

| Directory / File         | Purpose                             |
| ------------------------ | ----------------------------------- |
| `app.py`                 | Flask application and API endpoints |
| `segmentation_engine.py` | K-Means segmentation logic          |
| `templates/`             | Web interface                       |
| `models/`                | Saved trained models                |
| `uploads/`               | Uploaded images                     |
| `sample_images/`         | Sample images for testing           |
| `mlruns/`                | MLflow experiment data              |
| `artifacts/`             | Generated artifacts                 |
| `requirements.txt`       | Python dependencies                 |

> **Note:** Generated directories such as `mlruns/`, `uploads/`, `models/`, and `artifacts/` may be created or populated during application execution depending on the workflow.

---

# 🚀 Getting Started

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/image-segmentation-app.git
cd image_segmentation_app
```

## 2. Create a Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Run the Application

Start the Flask server:

```bash
python app.py
```

Then open:

```text
http://localhost:5000
```

The web application will be available in your browser.

---

# 🖥️ Web Application

The web interface provides an interactive workflow for image segmentation.

### Available controls

* Drag & drop image upload
* Sample image selection
* Cluster count selection
* Preprocessing selection
* Segmentation execution
* Optimal K detection
* Metrics visualization
* Segment color analysis
* Model management

### Supported preprocessing options

| Option      | Description            |
| ----------- | ---------------------- |
| `none`      | No preprocessing       |
| `enhance`   | Enhance image contrast |
| `normalize` | Normalize image data   |

---

# 🔌 REST API

## API Endpoints

| Method   | Endpoint                    | Description              |
| -------- | --------------------------- | ------------------------ |
| `GET`    | `/`                         | Web UI                   |
| `POST`   | `/api/segment`              | Segment an image         |
| `POST`   | `/api/find-optimal-k`       | Find optimal K           |
| `GET`    | `/api/sample-images`        | List sample images       |
| `GET`    | `/api/sample-images/<name>` | Retrieve sample image    |
| `GET`    | `/api/models`               | List saved models        |
| `POST`   | `/api/models/save`          | Save current model       |
| `POST`   | `/api/models/load`          | Load a saved model       |
| `DELETE` | `/api/models/<filename>`    | Delete a saved model     |
| `GET`    | `/api/health`               | Application health check |

---

# 📤 Segmentation API

### Endpoint

```text
POST /api/segment
```

### Request

```json
{
    "image": "<base64-encoded-image>",
    "n_clusters": 5,
    "preprocessing": "enhance",
    "track_mlflow": true
}
```

### Parameters

| Parameter       | Type    | Default   | Description             |
| --------------- | ------- | --------- | ----------------------- |
| `image`         | string  | Required  | Base64 encoded image    |
| `n_clusters`    | integer | `4`       | Number of clusters      |
| `preprocessing` | string  | `enhance` | Preprocessing method    |
| `track_mlflow`  | boolean | `true`    | Enable MLflow tracking  |
| `max_size`      | integer | `500`     | Maximum image dimension |

---

# 🧪 Python API Example

```python
import requests
import base64

# Read image
with open("image.jpg", "rb") as f:
    image_b64 = base64.b64encode(f.read()).decode()

# Send segmentation request
response = requests.post(
    "http://localhost:5000/api/segment",
    json={
        "image": image_b64,
        "n_clusters": 5,
        "preprocessing": "enhance",
        "track_mlflow": True
    }
)

result = response.json()

print(
    f"Silhouette Score: "
    f"{result['metrics']['silhouette_score']}"
)
```

---

# 🎯 Find Optimal K

The application can evaluate multiple cluster counts to identify an appropriate K value.

### Request

```python
response = requests.post(
    "http://localhost:5000/api/find-optimal-k",
    json={
        "image": image_b64,
        "k_min": 2,
        "k_max": 10
    }
)

result = response.json()

print(f"Best K: {result['best_k']}")
```

---

# 💾 Model Management

## Save a Model

```python
requests.post(
    "http://localhost:5000/api/models/save",
    json={
        "name": "my_model"
    }
)
```

## List Models

```python
models = requests.get(
    "http://localhost:5000/api/models"
).json()
```

## Load a Model

```python
requests.post(
    "http://localhost:5000/api/models/load",
    json={
        "filename": "my_model.joblib"
    }
)
```

---

# 📊 Evaluation Metrics

The application calculates multiple clustering quality metrics.

| Metric                      | Range   | Interpretation                                             |
| --------------------------- | ------- | ---------------------------------------------------------- |
| **Silhouette Score**        | -1 to 1 | Higher values generally indicate better cluster separation |
| **Davies-Bouldin Index**    | 0 to ∞  | Lower values indicate better separation                    |
| **Calinski-Harabasz Score** | 0 to ∞  | Higher values generally indicate better-defined clusters   |
| **Inertia**                 | 0 to ∞  | Lower values indicate tighter clusters                     |

### Silhouette Score

A higher silhouette score indicates that samples are generally closer to their own cluster than to neighboring clusters.

The application exposes this metric as part of the segmentation results.

---

# 📈 MLflow Experiment Tracking

MLflow can be used to track segmentation experiments.

Start the MLflow UI with:

```bash
mlflow ui --port 5001
```

Then open:

```text
http://localhost:5001
```

### Parameters Tracked

```text
n_clusters
preprocessing
image_height
image_width
total_pixels
```

### Metrics Tracked

```text
silhouette_score
davies_bouldin_index
calinski_harabasz_score
inertia
```

### Artifacts

The segmentation workflow can log the trained K-Means model in MLflow model format.

---

# 🧪 Testing

The project includes automated API tests covering the application's major endpoints.

## Start the Flask Server

```bash
python app.py
```

Open another terminal and run:

```bash
python test_api.py
```

### Quick Test

```bash
python test_api.py --quick
```

### Run a Specific Test Class

```bash
python test_api.py TestSegmentationEndpoint
```

### Run a Specific Test

```bash
python test_api.py TestSegmentationEndpoint.test_segment_image_basic
```

### Verbose Testing

```bash
python test_api.py -v
```

---

# ✅ Test Coverage

| Endpoint                        | Coverage             |
| ------------------------------- | -------------------- |
| `GET /api/health`               | ✓                    |
| `GET /api/mlflow/status`        | ✓                    |
| `GET /api/mlflow/runs`          | ✓                    |
| `POST /api/segment`             | ✓ Multiple scenarios |
| `POST /api/find-optimal-k`      | ✓                    |
| `GET /api/sample-images`        | ✓                    |
| `GET /api/sample-images/<name>` | ✓                    |
| `GET /api/models`               | ✓                    |
| `POST /api/models/save`         | ✓                    |
| `POST /api/models/load`         | ✓                    |
| `DELETE /api/models/<filename>` | ✓                    |

The supplied project documentation reports a test suite containing **29 tests**.

Example expected output:

```text
IMAGE SEGMENTATION API TEST SUITE

test_health_check ... ✓
test_mlflow_status ... ✓
test_segment_image_basic ... ✓
test_segment_image_with_mlflow ... ✓
...

Ran 29 tests in 45.123s

OK
```

---

# 🎨 Recommended K Values

The appropriate number of clusters depends on image complexity.

| Image Type     | Recommended K |
| -------------- | ------------: |
| Simple objects |           2–4 |
| Portraits      |           4–6 |
| Landscapes     |           5–8 |
| Complex scenes |          8–12 |

These are starting points; the optimal value can vary depending on the image.

---

# 💡 Tips for Better Results

1. Use **Find Optimal K** before segmentation when you are unsure about the cluster count.
2. Start with a smaller K value.
3. Increase K when the image contains more complex regions.
4. Try different preprocessing options.
5. Compare clustering metrics when evaluating different K values.
6. Save useful models for reuse when appropriate.

---

# 🔧 Troubleshooting

### Image is too large

The application supports resizing images to a maximum dimension.

The default `max_size` is:

```text
500
```

Large images may require more processing time.

### Poor segmentation

Try:

* Changing the K value.
* Using **Find Optimal K**.
* Trying a different preprocessing method.
* Comparing the evaluation metrics.

### MLflow is not tracking

Check:

```text
track_mlflow = True
```

and verify that the MLflow tracking environment is available.

You can also start the MLflow UI:

```bash
mlflow ui --port 5001
```

---

# 📌 Use Cases

This application can serve as a foundation for:

* Image preprocessing pipelines
* Computer vision experimentation
* Image region segmentation
* Color-based image analysis
* Visual pattern analysis
* ML experimentation and tracking
* Educational demonstrations of clustering-based segmentation

---

# 🔮 Future Improvements

Potential extensions include:

* Deep-learning-based segmentation
* Semantic segmentation models
* Instance segmentation
* GPU acceleration
* Batch image processing
* Cloud-based model storage
* Authentication and user management
* Docker containerization
* CI/CD integration
* Production deployment
* Advanced image feature extraction

---

# 📜 License

This project is released under the **MIT License**.

Feel free to use, modify, and extend the project according to the license terms.

---

## 👨‍💻 Project Summary

**Image Segmentation Web Application** demonstrates how classical machine learning, computer vision, REST APIs, interactive web applications, and experiment tracking can be combined into a complete end-to-end ML application.

**Core technologies:** Python • Flask • Scikit-learn • K-Means • MLflow • HTML/CSS/JavaScript
