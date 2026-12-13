# Wild Boar AI Detection & Field Deterrent System (YOLOv5 + Hardware + Telegram)

An end-to-end agricultural computer vision and hardware deterrent system built to detect wild boars (*Sus scrofa*) day and night, trigger an acoustic deterrent speaker, and send instant bounding-box photo alerts to farmers via **Telegram Bot**.

> **Interactive 7-Photo Gallery & Portfolio:** [edykurniawana.github.io](https://edykurniawana.github.io/)

## Problem Statement
Wild boars cause severe damage to cornfields and farmland, especially at night. Manual guarding is exhausting and unreliable. This project combines a custom-trained **YOLOv5** vision model with a standalone **12V battery-powered field tower** featuring an infrared night illuminator, Bluetooth acoustic deterrent speaker, and live Telegram notifications.

## Engineering Workflow
1. **Dataset Creation (5,854 Images in Roboflow):** Curated and labeled **5,854** wild boar images across varied field angles and lighting conditions, exported in YOLO format (`data.yaml`).
2. **Model Training (YOLOv5 on Google Colab T4 GPU):**
   - Base weights: `yolov5s.pt`
   - Input resolution: `640×640` (and `416×416` fast variant), batch size `16`, `50` epochs.
3. **Field Hardware & Power Architecture:**
   - **12V 9Ah Battery (`AM7Z4A`)** inside a lockable weather-protected steel enclosure.
   - **Buck Converter:** Regulated `12V 2A` rail for the **9-LED Infrared night illuminator** and `12V 5A` rail for the **audio amplifier & deterrent speaker**.
   - **Live Vision & Alerts:** Webcam feed processed locally by YOLOv5; detections trigger the Bluetooth audio deterrent and immediately send cropped bounding-box alerts (`⚠️ BABI TERDETEKSI!`) to Telegram.

## Tech Stack
- **Computer Vision:** Ultralytics YOLOv5, PyTorch, OpenCV, Roboflow (5,854 annotated images)
- **Hardware & Power:** 12V 9Ah Battery, Buck Converter, 9-LED Infrared Illuminator, Audio Amplifier + Deterrent Speaker, Steel Enclosure Tower
- **Alerts & Deployment:** Python, Telegram Bot API, Google Colab (T4 GPU)

## Quick Start
> **Security Note:** Store your Roboflow API key in an environment variable (`ROBOFLOW_API_KEY`) rather than hardcoding it in the notebook.

```bash
git clone https://github.com/ultralytics/yolov5
cd yolov5
pip install -r requirements.txt

# Train on exported dataset
python train.py --img 640 --batch 16 --epochs 50 --data path/to/data.yaml --weights yolov5s.pt --cache

# Run live webcam inference
python detect.py --weights runs/train/exp/weights/best.pt --img 640 --conf 0.5 --source 0
```

---

### Author
**Edy Kurniawan Aksan** — Electrical Engineering | Computer Vision, Python Automation & Web Monitoring  
Portfolio: [edykurniawana.github.io](https://edykurniawana.github.io/) • Upwork: [Profile](https://www.upwork.com/freelancers/~011f4b1a434345fafd) • Email: `edykurniawanelektronika@gmail.com`
