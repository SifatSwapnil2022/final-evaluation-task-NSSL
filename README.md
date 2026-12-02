# Final Evaluation – ML Intern: Furniture Rack 

An object detection and depth estimation project developed as part of the **NSSL ML Intern Final Evaluation**.

The system detects furniture objects, estimates their dimensions (Width × Height × Depth), and flags uncertain measurements for manual verification.

## 1. Project Overview

The project has two main components:

- **Part 1 – Object Detection:** YOLOv8 detects 8 furniture categories.
- **Part 2 – Depth Estimation:** Depth Anything V2 estimates metric depth to calculate approximate 3D dimensions.

### Supported Classes

Chair, Sofa, Bed, Table, Desk, Dresser, Night Stand, Bookshelf.

## 2. Dataset

- Open Images V7: Primary dataset for all 8 classes.
- COCO 2017: Additional training data for chair, sofa, bed, and table.
- Total images: 15,399
- Total bounding boxes: 50,571
- Test images: 1,320 (Open Images only)

Repeat Factor Sampling (RFS) was used to reduce class imbalance.

## 3. Models

| Component | Selected Model |
|---|---|
| Object Detection | YOLOv8s (COCO pretrained, fine-tuned) |
| Depth Estimation | Depth Anything V2 Metric Indoor Small |

### Trained Detection Models

- YOLOv8s pretrained
- YOLOv8s scratch
- YOLOv8n pretrained
- YOLOv8n scratch

## 4. Final Evaluation Results

| Metric | Result |
|---|---:|
| Test mAP@0.5 | 0.559 |
| Test mAP@0.5:0.95 | 0.411 |
| Precision | 0.605 |
| Recall | 0.527 |
| Parameters | 11.1M |
| Model Size | 22.5 MB |
| CPU Inference Time | 166–206 ms/image |

**Selected operating point:**
- Confidence: 0.312
- NMS IoU: 0.5
- NMS: Class-aware

## 5. Dimension Estimation

The system estimates:

- Width (W): Bounding box width × 0.5 cm/pixel
- Height (H): Bounding box height × 0.5 cm/pixel
- Depth (D): Estimated using metric depth values inside the detected object.

Class-specific dimension ranges are applied to identify suspicious measurements.

The system also identifies:
- Partial objects (touching image boundaries).
- Suspicious measurements (values requiring clamping).
- Missing depth values (using typical class depth).

Measurements require user verification, particularly for images not captured at the specified calibration distance.

## 6. Project Structure

```text
ML_NSSL/
│
├── Code_Depth_Estimation/
│   └── depth-part2-ipynb.ipynb
│
├── Code_Model_Training/
│   ├── training-v2.ipynb
│   └── training_1.ipynb
│
├── Models/
│   ├── nanoYOLOv8/
│   ├── smallYOLOv8_pre/
│   ├── yolov8_scratch/
│   └── yolov8n_pre/
│
├── Report/
│   └── Evaluation_Report.docx
│
├── .gitignore
└── README.md
```



## 7. Technologies Used

- Python
- PyTorch
- Ultralytics YOLOv8
- Depth Anything V2
- Open Images V7
- COCO 2017
- Jupyter Notebook
- Kaggle GPU (Tesla T4)



---

**Project:** NSSL ML Intern Final Evaluation  
**Author:** MD Sifatullah Sheikh  
**GitHub:** [SifatSwapnil2022](https://github.com/SifatSwapnil2022)
