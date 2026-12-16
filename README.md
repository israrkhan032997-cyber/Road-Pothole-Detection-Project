# Road Pothole Detection System

A Streamlit web app that detects potholes in road photos using a YOLOv8n model trained on a public pothole dataset. Upload a road image to view bounding boxes, confidence scores, and a Low, Medium, or High risk level.

## Live Demo

https://roadpotholeproject-ztswqzxfsmgi8itxzxryfq.streamlit.app/

## Tech Stack

- Python 3.11
- Ultralytics YOLOv8 (yolov8n base model)
- Streamlit
- OpenCV (headless)
- NumPy, Pandas, Pillow, PyYAML

## What It Does

- Detects potholes in JPG, JPEG, and PNG road images
- Draws bounding boxes and confidence scores on every detected pothole
- Displays pothole count, average confidence, and maximum confidence
- Classifies risk by pothole count: 0 is Low, 1 to 3 is Medium, 4 or more is High
- Adjusts confidence and IOU thresholds from the sidebar
- Shows original and annotated images side by side
- Downloads the annotated result as a PNG
- Lists each detection with bounding box coordinates, size, and image area share

## Project Structure

```
Road-Pothole-Detection-Project/
  README.md
  .gitignore
  pothole_detection/
    app.py              Streamlit application
    train.py            Model training script
    data.yaml           YOLO dataset configuration
    requirements.txt    Python dependencies
    models/best.pt      Trained model weights
    utils/
      preprocess.py     Converts VOC XML labels to YOLO format and splits train/val
      visualize.py      Draws boxes, builds the detection summary and stats overlay
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/israrkhan032997-cyber/Road-Pothole-Detection-Project.git
   cd Road-Pothole-Detection-Project/pothole_detection
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```
   On macOS or Linux, activate with `source venv/bin/activate`.
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Start the local server:
   ```bash
   streamlit run app.py
   ```

The app opens at `http://localhost:8501`. The trained weights are included in `models/best.pt`, so no training is needed to run it.

## Environment Variables

None. The app requires no API keys or secrets.

## Retrain the Model (Optional)

The model was trained on the [Pothole Detection dataset on Kaggle](https://www.kaggle.com/datasets/andrewmvd/pothole-detection) (Pascal VOC annotations, one class: `pothole`).

1. Download the dataset and extract it into `pothole_detection/raw_dataset/` so it contains `images/` and `annotations/`.
2. Convert the labels and create the 80/20 train and validation split:
   ```bash
   python utils/preprocess.py
   ```
3. Train for up to 40 epochs (early stopping after 15 epochs without improvement):
   ```bash
   python train.py
   ```
   The best checkpoint is copied to `models/best.pt`.

If you run out of GPU memory, lower `BATCH` in `train.py`.

## Deployment

Hosted on Streamlit Community Cloud with `pothole_detection/app.py` as the main file. Dependencies come from `pothole_detection/requirements.txt` and the Python version from `pothole_detection/.python-version`.

## Author

Israr Khan
https://github.com/israrkhan032997-cyber
