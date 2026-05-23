# Lane Detection with Sliding Windows

A computer vision project that detects road lanes from dashcam-style video using **OpenCV** and **NumPy**. The pipeline uses perspective warping, HSV color thresholding, histogram-based lane seeding, and a **sliding-window** search to track left and right lane lines frame by frame.

This repository also includes a **Hough transform** baseline and an extended script that maps detected lanes back onto the original view and estimates driving-related metrics (curvature, lane offset, steering angle).

---

## What This Project Does

| Stage | Description |
|--------|-------------|
| **Video input** | Reads lane footage and resizes frames to 640×480 |
| **Perspective transform** | Warps the road to a bird's-eye view so lanes appear roughly parallel |
| **HSV thresholding** | Isolates lane markings with tunable color bounds (OpenCV trackbars) |
| **Histogram peaks** | Finds initial left/right lane positions from the bottom half of the mask |
| **Sliding windows** | Steps upward in 40 px bands, recenters windows on lane pixels via contours |
| **Lane overlay (v2)** | Fills the lane corridor, warps it back, and blends with the original frame |
| **Autonomous metrics** | Fits polynomials, estimates curvature, offset, and a steering indicator |

---

## Repository Structure

| File | Purpose |
|------|---------|
| `LaneDetection.py` | Core pipeline: bird's-eye view, threshold mask, histogram, sliding windows |
| `LaneDetection_v2.py` | Same detection + green lane overlay mapped back to the camera view |
| `autonomousVehicle.py` | Lane detection plus curvature, lane offset, steering angle, and HUD text |
| `hough_transform_lane_detection.py` | Alternative approach using Canny edges, ROI mask, and probabilistic Hough lines |

---

## How the Sliding-Window Pipeline Works

```mermaid
flowchart LR
    A[Video frame] --> B[Perspective warp]
    B --> C[HSV threshold]
    C --> D[Histogram peaks]
    D --> E[Sliding windows]
    E --> F[Lane points]
    F --> G[Overlay / metrics]
```

1. **Four source points** on the frame define the trapezoid that becomes a top-down rectangle after `cv2.getPerspectiveTransform`.
2. **HSV `inRange`** builds a binary mask of lane-colored pixels. Trackbars let you tune bounds for different lighting and road paint.
3. A **column histogram** on the lower half of the mask picks the strongest left and right peaks as starting positions.
4. **Sliding windows** (100 px wide, 40 px tall) move up the image; contour centroids shift each window toward the lane.
5. In **v2** and **autonomous** scripts, collected x-positions form a quadrilateral, are highlighted in green, and inverse-warped onto the original frame.

---

## Requirements

- Python 3.8+
- OpenCV (`opencv-python`)
- NumPy

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Setup

1. Clone the repository:

```bash
git clone https://github.com/Aditya-Singh-SSJ2/Lane_Detection_Sliding_Windows.git
cd Lane_Detection_Sliding_Windows
```

2. Add your test videos in the project root (not included in the repo because of size):

| Script | Expected video file |
|--------|---------------------|
| `LaneDetection.py`, `LaneDetection_v2.py`, `autonomousVehicle.py` | `LaneVideo.mp4` |
| `hough_transform_lane_detection.py` | `test2.mp4` |

3. Run any script from the project folder.

---

## Usage

**Basic sliding-window detection** (multiple debug windows):

```bash
python LaneDetection.py
```

**Detection with lane area drawn on the original video**:

```bash
python LaneDetection_v2.py
```

**Lane detection + curvature, offset, and steering visualization**:

```bash
python autonomousVehicle.py
```

**Hough transform baseline** (Canny + ROI + line averaging):

```bash
python hough_transform_lane_detection.py
```

### Controls

- Adjust **HSV trackbars** in the `Trackbars` window to improve the binary mask for your video.
- Press **ESC** to exit any script.

### Windows You Will See

- **LaneDetection.py**: Original, Bird's Eye View, threshold mask, sliding-window debug view.
- **LaneDetection_v2.py** / **autonomousVehicle.py**: Above plus final lane overlay on the camera frame.
- **autonomousVehicle.py**: On-screen text for curvature (m), lane offset (m), and steering angle (deg), plus a blue heading line.
- **hough_transform_lane_detection.py**: Canny edges, ROI, and combined result.

---

## Tuning Tips

- If lanes disappear in the mask, widen HSV bounds slowly using the trackbars.
- Perspective points (`tl`, `bl`, `tr`, `br`) are tuned for 640×480; recalibrate them if you change resolution or camera angle.
- For the Hough script, adjust the ROI polygon in `region_of_interest()` to match your road geometry.

---

## Limitations

- Designed for **clear highway-style** lane markings and fixed camera geometry.
- Curvature and steering values in `autonomousVehicle.py` are **educational approximations**, not production ADAS outputs.
- Performance depends on lighting, road quality, and correct HSV / perspective calibration.

---

## Tech Stack

- **Python**
- **OpenCV** — capture, warping, thresholding, contours, drawing
- **NumPy** — histograms, polynomial fit, geometry

---

## License

This project is open source under the [MIT License](LICENSE).
