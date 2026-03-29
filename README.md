# 🔧 Workshop Tool Detection System
**YOLOv8 + Roboflow + Streamlit** — real-time detection dashboard

---

## Quick Start

### 1. Setup environment
```bash
# Linux / macOS
bash setup.sh

# Windows
setup.bat
```

### 2. Add your dataset
- Export from [Roboflow](https://roboflow.com) → **YOLOv8 format**
- Unzip and rename the folder to `dataset/`
- Open `dataset/data.yaml` and set:
```yaml
train: dataset/train/images
val:   dataset/valid/images
test:  dataset/test/images

nc: 4
names: ["hammer", "wrench", "pliers", "screwdriver"]
```

### 3. Train
```bash
python train.py
```
Best weights → `runs/detect/tool_detector/weights/best.pt`

### 4. Run the dashboard
```bash
streamlit run app.py
# Open http://localhost:8501
```

### 5. (Optional) Raw webcam window
```bash
python detect.py
# ESC or Q to quit | S to save screenshot
```

---

## Project Structure
```
tool_detection/
├── dataset/              ← Roboflow export
│   ├── train/
│   ├── valid/
│   ├── test/
│   └── data.yaml
├── runs/                 ← auto-created by training
├── screenshots/          ← saved captures
├── train.py              ← training script
├── detect.py             ← standalone webcam detection
├── app.py                ← Streamlit dashboard
├── requirements.txt
├── setup.sh              ← Linux/macOS setup
├── setup.bat             ← Windows setup
└── README.md
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `Model not found` | Run `python train.py` first; or run `python detect.py` after training / set `WEIGHTS` to `yolov8n.pt` in `detect.py` |
| `Camera not found` | Change camera index in sidebar (try 1 or 2) |
| Slow FPS | Lower confidence threshold; reduce max FPS cap |
| OOM during training | Reduce `BATCH_SIZE` in `train.py` to 8 or 4 |
| No detections | Lower confidence threshold; verify dataset labels |
| Wrong predictions | Add more labeled images to your dataset |

---

## GPU Acceleration (optional)
```bash
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118
```
Training auto-detects CUDA if available.
"# tools_detection" 
