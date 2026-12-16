# Road Pothole Detection System

A web app that detects potholes in road images and reports how many were found with a Low, Medium or High risk level. It uses a trained YOLOv8 model, so damaged road sections can be spotted without checking photos by hand.

## Live Demo
https://1-mentorship-program--devsil-dh8p57seyquaw6pvtszaws.streamlit.app/

## Screenshot
![App screenshot](assets/screenshot.png)

## Features
- Upload a JPG, JPEG or PNG road image and get potholes marked with boxes
- Confidence score shown on every detection
- Pothole count, average confidence and maximum confidence
- Risk level by pothole count: 0 is Low, 1 to 3 is Medium, 4 or more is High
- Confidence and IOU thresholds adjustable from the sidebar
- Original and annotated images shown side by side
- Annotated result can be downloaded as a PNG
- Table of every detection with its coordinates, size and share of the image area

## Tech Stack
- Model: YOLOv8 nano (Ultralytics, PyTorch), trained on a single class: pothole
- Web app: Streamlit
- Image processing: OpenCV, NumPy, Pillow
- Data handling: Pandas, PyYAML
- Language: Python 3.11 or newer
- Dataset: Pothole Detection dataset from Kaggle (Pascal VOC annotations)

## Getting Started
1. Clone the repository: `git clone https://github.com/israrkhan032997-cyber/Road-Pothole-Detection-Project.git`
2. Go to the app folder: `cd Road-Pothole-Detection-Project/pothole_detection`
3. Create and activate a virtual environment: `python -m venv venv` then `venv\Scripts\activate` (on macOS or Linux: `source venv/bin/activate`)
4. Install dependencies: `pip install -r requirements.txt`
5. Start the app: `streamlit run app.py`

The app opens at http://localhost:8501. The trained weights are already included in `models/best.pt`, so no training is needed.

## Environment Variables
None. This project does not use any API keys or secrets.

## Project Structure
```
Road-Pothole-Detection-Project/
  README.md
  packages.txt              System libraries for OpenCV on Streamlit Cloud
  assets/screenshot.png
  pothole_detection/
    app.py                  Streamlit application
    train.py                Model training script
    data.yaml               YOLO dataset configuration
    requirements.txt        Python dependencies
    models/best.pt          Trained model weights
    utils/
      preprocess.py         Converts VOC XML labels to YOLO format and splits train and validation sets
      visualize.py          Draws boxes, builds the detection summary and stats overlay
```

## Retrain the Model (optional)
1. Download the Kaggle Pothole Detection dataset and extract it into `pothole_detection/raw_dataset/` so it contains `images/` and `annotations/`.
2. Convert labels and create the 80/20 split: `python utils/preprocess.py`
3. Train: `python train.py` (up to 40 epochs, early stopping after 15 epochs without improvement). The best checkpoint is copied to `models/best.pt`.

## Deployment
Hosted on Streamlit Community Cloud with `pothole_detection/app.py` as the main file. Python packages come from `pothole_detection/requirements.txt`. The root `packages.txt` installs `libgl1` and `libglib2.0-0`, which OpenCV needs on the server.

## Limitations
- Works on single images only, not video
- Trained on one public dataset, so accuracy can drop on road types, lighting or camera angles the dataset does not cover
- The risk level depends only on how many potholes are found, not on their size or depth

## Author
Israr Khan
https://github.com/israrkhan032997-cyber
