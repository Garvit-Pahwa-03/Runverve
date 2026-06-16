# GymLytics 🏋️

Real-time AI-powered exercise tracking using your webcam. Detects body pose, measures joint angles, and counts reps — no wearables needed.

---

## Supported Exercises

| Exercise | Metric |
|---|---|
| Push-ups | Rep count |
| Squats | Rep count |
| Lunges | Rep count |
| Shoulder Taps | Tap count (left + right) |
| Plank | Hold duration (seconds) |

---

## How It Works

1. **Pose Detection** — MediaPipe extracts 33 body landmarks from each video frame
2. **Angle Computation** — Joint angles are calculated using vector dot products between connected landmarks (e.g. hip–knee–ankle for squats)
3. **Rep Counting** — A state machine tracks angle crossing thresholds to count completed reps
4. **Visual Overlay** — OpenCV draws landmarks, joint lines, angle values, progress bars, and rep counts directly onto the live feed

---

## Project Structure

```
gymlytics/
├── main.py                  # Entry point, CLI argument parsing
├── src/
│   ├── ThreadedCamera.py    # Threaded frame capture for low-latency streaming
│   ├── utils.py             # Angle math, coordinate mapping, drawing helpers
│   └── exercies/
│       ├── Exercise.py      # Abstract base class
│       ├── Pushup.py
│       ├── Squat.py
│       ├── Lunges.py
│       ├── Plank.py
│       └── ShoulderTap.py
```

---

## Installation

```bash
git clone https://github.com/yourusername/gymlytics.git
cd gymlytics
pip install -r requirements.txt
```

**Requirements:**
- Python 3.8+
- mediapipe
- opencv-python
- numpy

---

## Usage

```bash
python main.py -type <exercise> -source <video_source>
```

**Examples:**

```bash
# Use webcam (0 = default camera)
python main.py -type pushup -source 0

# Use a video file
python main.py -type squat -source /path/to/video.mp4

# All supported types
python main.py -type pushup -source 0
python main.py -type squat -source 0
python main.py -type lunges -source 0
python main.py -type plank -source 0
python main.py -type shouldertap -source 0
```

Press **ESC** to exit.

---

## Tech Stack

- **MediaPipe** — Pose landmark detection
- **OpenCV** — Video capture, frame rendering, visual overlays
- **NumPy** — Vector math, coordinate interpolation
- **Python threading** — Concurrent frame capture and processing

---

## Developed at

Built as part of an internship project at **Runverve**.
