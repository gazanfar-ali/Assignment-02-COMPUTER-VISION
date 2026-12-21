AI 375 Assignment 2: Small Object Detection with YOLOv8

DATASET
VisDrone2019-DET, downloaded and converted by Ultralytics (VisDrone.yaml).
Splits: train / val (model selection) / test-dev (final evaluation).
Image counts: [copy from notebook section 2]

PREPROCESSING
Classes mapped to six shared with COCO: person (pedestrian, people), bicycle,
car (car, van), motorcycle (motor), bus, truck. tricycle and awning-tricycle
removed. Images resized to 640 by Ultralytics. Training augmentation: Ultralytics
defaults.

TRAINING
yolov8s, up to 50 epochs (patience 15), batch 16, image size 640, SGD,
lr0 0.01, momentum 0.937, weight decay 0.0005. Random seed 42.

ENVIRONMENT
GPU and Python version: [copy from notebook section 8]
Libraries: see requirements.txt

REPRODUCE
1. Open yolov8_visdrone.ipynb in a GPU runtime and run all cells.
2. Results are saved in outputs/; best weights in outputs/finetune/weights/best.pt.
3. Demo: pip install ultralytics, then python demo.py --weights best.pt --source 0

REAL-TIME OBJECT DETECTION DEMO
File: demo.mp4 (script: demo.py, weights: weights/best.pt)
The fine-tuned model runs on a live webcam feed for about 18 seconds and shows
bounding boxes, class labels, confidence scores and FPS.

Run from the repository folder:
  pip install ultralytics
  python demo.py --weights weights/best.pt --source 0

Video source used: [describe what the webcam was pointed at]
Computer used (CPU/GPU): [fill in]
