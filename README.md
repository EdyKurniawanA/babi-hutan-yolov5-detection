# Wild Boar Detection — Custom YOLOv5 Computer Vision Pipeline

An end-to-end computer vision project designed to detect wild boars (*Sus scrofa*) in agricultural and field environments using a custom-trained **YOLOv5** object detection model deployed on a local machine via webcam feed.

> **Portfolio & Live Case Studies:** [edykurniawana.github.io](https://edykurniawana.github.io/)

## Problem Statement
Wild boars cause significant crop damage in rural and agricultural areas. Manual monitoring is impractical across wide fields, so this project demonstrates an affordable, real-time computer vision detection pipeline capable of running locally on standard camera/webcam feeds.

## Engineering Workflow
1. **Dataset Collection & Curation:** Collected and curated a large dataset of wild boar images across varied lighting and field angles, removing low-quality or ambiguous samples.
2. **Annotation & Versioning (Roboflow):** Labeled bounding boxes, exported YOLO-format annotations (`data.yaml`), and applied preprocessing/augmentation for model generalization.
3. **Model Training (YOLOv5s on Google Colab GPU):**
   - Base weights: `yolov5s.pt`
   - Input resolution: `416x416`
   - Batch size: `16`, Epochs: `50`, cached dataset training
4. **Local Deployment:** Exported trained weights (`best.pt`) and deployed real-time inference locally on a webcam stream for continuous detection.

## Tech Stack
- **Model & Framework:** Ultralytics YOLOv5, PyTorch
- **Dataset Management:** Roboflow
- **Training Environment:** Google Colab (CUDA GPU), Jupyter Notebook
- **Local Inference:** Python, OpenCV

## Quick Start (Training & Inference)
> **Security Note:** Store your Roboflow API key in an environment variable (`ROBOFLOW_API_KEY`) instead of hardcoding it inside the notebook.

```bash
# 1. Clone YOLOv5 and install dependencies
git clone https://github.com/ultralytics/yolov5
cd yolov5
pip install -r requirements.txt

# 2. Train on exported Roboflow dataset
python train.py --img 416 --batch 16 --epochs 50 --data path/to/data.yaml --weights yolov5s.pt --cache

# 3. Run real-time inference on local webcam (source 0)
python detect.py --weights runs/train/exp/weights/best.pt --img 416 --conf 0.4 --source 0
```

## Repository Contents
- `babi_hutan_yolo_detection.ipynb` — Complete Colab notebook covering environment setup, dataset download, and YOLOv5 training.

---

### Author
**Edy Kurniawan Aksan** — Electrical Engineering | Computer Vision, Python Automation & Web Monitoring  
Portfolio: [edykurniawana.github.io](https://edykurniawana.github.io/) • LinkedIn: [edy-kurniawan-a-](https://www.linkedin.com/in/edy-kurniawan-a-/)
