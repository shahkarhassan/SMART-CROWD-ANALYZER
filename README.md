# Smart Crowd Analyzer

Computer-vision prototypes for understanding movement and basic audience attributes in public-space video. The project began as a final-year engineering project focused on shopping-mall analytics.

[Portfolio case study](https://shahkarhassan.github.io/crowd.html)

## What is implemented

- **People counting:** select a region of interest, detect pedestrians with OpenCV HOG + SVM, suppress overlapping detections, and estimate entries/exits from movement across the frame midpoint.
- **Group proximity:** a distance-based experiment for identifying nearby detections.
- **Facial attributes:** notebooks for age/gender and emotion classification, plus a DeepFace experiment.
- **Interface prototype:** a Tkinter navigation shell for people count, group count, demographics, and customer-satisfaction views.

## Code map

| Area | File |
| --- | --- |
| Counting and group prototype | [`Updated peoplecounter/peoplecountermyy.py`](Updated%20peoplecounter/peoplecountermyy.py) |
| Desktop interface | [`GUIcode.py`](GUIcode.py) |
| Age and gender experiment | [`Age_and_Gender_Prediction.ipynb`](Age_and_Gender_Prediction.ipynb) |
| Emotion experiment | [`Emotion_Detection.ipynb`](Emotion_Detection.ipynb) |
| DeepFace experiment | [`deepface.ipynb`](deepface.ipynb) |
| Face dataset capture | [`faceDataset.py`](faceDataset.py) |

## Run the counting prototype

The code is a preserved research prototype and uses APIs from its original OpenCV environment.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements-counting.txt
python "Updated peoplecounter/peoplecountermyy.py" \
  --video "Updated peoplecounter/Input/your-video.mp4" \
  --roi\ creation\ mode manually
```

The program asks you to select an ROI, displays an annotated feed, and writes an output video. Press `q` to stop.

## Method notes

The public prototype uses HOG/SVM pedestrian boxes, non-max suppression, SIFT feature matching, and midpoint crossing logic. These heuristics are sensitive to occlusion, lighting, viewpoint, and long dwell times near the boundary. The interface demo in the portfolio uses synthetic events and is not presented as a live inference result.

## Responsible-use note

Facial-attribute models can be inaccurate and biased across demographic groups. They should not be used for consequential decisions or identity claims without rigorous validation, consent, and privacy safeguards.

## Status

Academic prototype, preserved for reproducibility and portfolio review. A modern follow-up would use explicit multi-object tracking, annotated evaluation clips, and separate counting-error and latency metrics.

## License

MIT. See [`LICENSE`](LICENSE).
