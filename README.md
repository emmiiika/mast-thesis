# Sign Language Gesture Scoring

Master's thesis project for evaluating how closely a user reproduces a Slovak
sign language gesture compared to a reference video. The application records
the user from a webcam, extracts hand landmarks with MediaPipe, and produces
a similarity score against a chosen reference sign.

## How it works

1. A reference video is annotated with MediaPipe `HandLandmarker` and the
   per-frame landmarks are cached on disk.
2. The user records the same gesture via webcam; landmarks are extracted the
   same way.
3. The two landmark sequences are normalized (translation to wrist, scale by
   palm size) and aligned in time with DTW.
4. A combined Euclidean + cosine similarity score is computed under a chosen
   strategy from [Scoring.py](Scoring.py) and shown live in the UI.

## Project layout

- [main.py](main.py) — application entry point, launches the Qt window.
- [UI.py](UI.py) — PySide6 UI: video panes, progress bar, trim markers, scoring
  display.
- [HandAnnotation.py](HandAnnotation.py) — MediaPipe-based landmark detection,
  caching, and video annotation.
- [Scoring.py](Scoring.py) — similarity metrics, DTW alignment, and the
  `SCORING_STRATEGIES` preset table used for tuning.
- [LandmarkIndices.py](LandmarkIndices.py) — named constants for the 21
  MediaPipe hand landmarks.
- [hand_landmarker.task](hand_landmarker.task) — MediaPipe model asset.
- [videos/referenceVideos/](videos/referenceVideos/) — reference sign videos
  (`dom`, `hrad`, `oko`, `pes`, `slovo`, …).
- [strategies/](strategies/) — text dumps produced by batch comparison runs;
  one row per (user video, reference, strategy) with the resulting scores and
  distances. Used as input by the [results/](results/) scripts.
- [tests/](tests/) — scripts that exercise the scoring/normalization code to
  check correctness, plus the batch driver
  ([compare_strategies.py](tests/compare_strategies.py)) that produces the
  comparison dumps in [strategies/](strategies/).
- [results/](results/) — analysis scripts that read the comparison dumps in
  [strategies/](strategies/) and compute aggregate statistics (per-user,
  per-gesture, per-camera-view, …) over the recorded runs.
- [visualizations/](visualizations/) — DTW alignment plots and other figures.
- [examples/](examples/) — small standalone scripts used while prototyping
  MediaPipe and Qt integration.

## Requirements

See [requirements.txt](requirements.txt):

- mediapipe
- opencv-python
- numpy
- PySide6
- matplotlib (used by the scripts in [visualizations/](visualizations/))

## Running

```sh
python main.py
```

The first run on a new reference video will run MediaPipe to produce and cache
landmarks; subsequent runs load the cached annotations.

## Switching scoring strategies

Edit `SCORING_STRATEGY` at the top of [UI.py](UI.py) (or change the strategy
passed to `Scoring(...)`). Available strategies are defined in
`SCORING_STRATEGIES` in [Scoring.py](Scoring.py) — `original`,
`relaxed_distances`, `lower_activity`, `cosine_heavy`, `all_combined`,
`strict_distances`, `euclid_heavy`. They tune `euclideanMaxDistance`,
`euclideanWeight`, `cosineWeight`, and `activityThreshold`.

## Evaluating strategies

To regenerate the comparison data and statistics:

1. Run [tests/compare_strategies.py](tests/compare_strategies.py) to score
   every recorded user video against every reference under every strategy;
   the output is written into [strategies/](strategies/).
2. Run the scripts in [results/](results/) to compute aggregate statistics
   (e.g. [avg_score_by_category.py](results/avg_score_by_category.py),
   [per_gesture_matching.py](results/per_gesture_matching.py)) over those
   dumps.
