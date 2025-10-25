# Image Processing Experiments — Filtering, Edge Detection, Feature Points, and Camera Calibration
## Authored by Derwin Rustanly (13522115)

This project consists of a series of digital image processing experiments using **OpenCV**, **scikit-image**, and **NumPy**. The main objective is to explore the practical implementation of classical image processing techniques, including **Image Filtering**, **Edge Detection**, **Feature Point Extraction**, and **Camera Geometry & Calibration**.  

Each experiment is organized as a structured task and includes quantitative evaluation metrics such as **PSNR**, **SSIM**, **Edge Ratio**, and **Shannon Entropy** to assess the quality and robustness of each method.

---

## 1. Task Overview

| Task | Topic | Description | Output |
|------|--------|-------------|---------|
| **Task 1** | Filtering | Implementation of Gaussian, Median, Bilateral, Sobel, and Laplacian filters with varying kernel and sigma parameters | `filtering_results.csv` |
| **Task 2** | Edge Detection | Edge extraction using Sobel, Canny, and Prewitt operators with entropy-based evaluation | `edge_results.csv` |
| **Task 3** | Feature Points Detection | Detection of keypoints using Harris, FAST, ORB, and SIFT algorithms on standard and personal images | `featurepoints_results.csv` |
| **Task 4** | Camera Geometry & Calibration | Homography transformation and camera calibration (intrinsic, distortion, rotation, translation) | `homography_transformation.csv`, `intrinsic_parameters.csv`, etc. |

---

## 2. Environment Setup

This project uses **[uv](https://github.com/astral-sh/uv)** as the environment manager for fast and deterministic Python dependency management.

### Installation
```bash
pip install uv
```

### Environment Synchronization
```bash
uv sync
```

The command above creates a virtual environment and installs all dependencies defined in the `pyproject.toml` file.

---

## 3. Dependencies

All dependencies are managed through the `pyproject.toml` file. The primary libraries are:

```toml
[project]
name = "image-processing-tasks"
version = "1.0.0"
requires-python = ">=3.10"

dependencies = [
    "numpy",
    "opencv-python",
    "matplotlib",
    "pandas",
    "scikit-image",
]
```

---

## 4. Running Each Task


Each task is implemented as an interactive Jupyter Notebook. 

Then, open one of the following notebooks:

1. 01_filtering/01_filtering.ipynb
2. 02_edge_detection/02_edge_detection.ipynb
3. 03_feature_points/03_feature_points.ipynb
4. 04_geometry/04_geometry.ipynb

Each notebook will automatically display the results of the computations, generate visualizations, and export CSV files for quantitative evaluation.

## 5. Dataset Description

| Image Type | Source | Description |
|-------------|---------|--------------|
| **Standard** | `skimage.data` | Synthetic images with controlled visual properties such as *cameraman.png*, *coins.png*, and *checkerboard.png* |
| **Personal** | Captured via digital camera | Real-world images (human portrait in natural lighting for Task 1–2, and urban scene for Task 3) |

Personal images were used to assess the robustness of algorithms under non-uniform lighting and complex texture conditions, while standard images provided a controlled baseline for consistent comparison.

---

## 6. Output Files

Each experiment produces structured CSV outputs for analysis:

- `filtering_results.csv` — Mean, Variance, PSNR, SSIM
- `edge_results.csv` — Edge Ratio, Shannon Entropy
- `featurepoints_results.csv` — Number of features, Mean response, Spatial distribution
- `homography_transformation.csv`, `intrinsic_parameters.csv`, etc. — Camera calibration parameters

All visual results are displayed using Matplotlib during runtime.

---

## 7. Workflow Architecture
![Workflow Pipeline](pipeline.png)


---

## 8. Notes and Reflections

- Standard images yield more stable and consistent results due to their controlled lighting and contrast.
- Personal images introduce realistic challenges such as uneven illumination and natural background noise.
- Gaussian and Bilateral filters perform best for real-world images as they preserve edges while reducing noise.
- The Canny detector provides the most balanced edge results, combining sensitivity and precision.
- SIFT and ORB produce robust keypoint detection in urban scenes with repetitive structures.
- Camera calibration using *checkerboard.png* produces accurate intrinsic and distortion parameters, emphasizing the importance of geometrically regular patterns in spatial modeling.

---

## 9. License

This project is developed for academic purposes under the course **IF5152 Computer Vision** and is open for reuse with proper attribution.

