# 🚶 People Flow Detection & Heatmap Visualization

A computer vision project that detects and tracks people in video footage, counts how many people enter or leave a defined area, and visualizes movement patterns through a heatmap.

The project uses **Ultralytics YOLOv8** for person detection and **ByteTrack** for maintaining object identities across video frames. With OpenCV and Supervision, it processes the video, tracks individual movements, and generates useful visual insights.

## 📌 Project Overview

The main goal of this project was to understand how object detection and multi-object tracking can be combined to analyze people's movement in a video.

Instead of simply detecting people in individual frames, the system follows their movements across consecutive frames. It uses two horizontal reference lines to identify entry and exit movements and maintains separate counters for both directions.

A movement heatmap is also generated to highlight areas where people are frequently present.

## ✨ Key Features

- **Person Detection:** Detects people using a pretrained Ultralytics YOLOv8 model.
- **Object Tracking:** Uses ByteTrack to assign and maintain unique IDs for detected people.
- **Entry & Exit Counting:** Counts people crossing two horizontal reference lines in opposite directions.
- **Trajectory Visualization:** Displays the movement paths of tracked individuals.
- **Live Counter Display:** Shows IN and OUT counts directly on processed video frames.
- **Movement Heatmap:** Visualizes accumulated people movement using bounding-box center positions.
- **Heatmap Overlay:** Combines the generated heatmap with the original video frame for easier interpretation.
- **Video Processing:** Saves the annotated output as an MP4 video.

## ⚙️ Project Workflow

The system follows a straightforward processing pipeline:

1. Load the input video.
2. Initialize the pretrained YOLOv8 model.
3. Detect people in each video frame.
4. Convert detections into the Supervision format.
5. Apply ByteTrack to maintain unique tracking IDs.
6. Track the bottom-center position of each detected person.
7. Compare previous and current positions to identify line crossings.
8. Update IN and OUT counters based on movement direction.
9. Draw bounding boxes, tracking IDs, trajectories, and counters.
10. Generate and save the final movement heatmap and overlay.

## 🚪 Entry & Exit Counting Logic

Two horizontal lines are defined in the video frame:

- **Upper Line:** Positioned at approximately 35% of the frame height.
- **Lower Line:** Positioned at approximately 65% of the frame height.

The counting logic works as follows:

| Movement | Condition | Counter |
|---|---|---|
| Downward crossing | Person crosses the upper line from above | IN |
| Upward crossing | Person crosses the lower line from below | OUT |

Each tracked ID is counted only once to avoid duplicate counting during the same tracking session.

## 🔥 Heatmap Generation

The heatmap is created using the tracked people's bottom-center positions.

For each detected person, the system accumulates intensity around their position. The accumulated heatmap is then normalized, smoothed using Gaussian Blur, and converted into a colored visualization using OpenCV's JET colormap.

Two visual outputs are generated:

- Standalone people flow heatmap.
- Heatmap overlay combined with the original video frame.

## 🛠️ Technologies Used

- Python
- Ultralytics YOLOv8
- ByteTrack
- OpenCV
- Supervision
- NumPy
- Matplotlib
- FFmpeg
- Google Colab

## 📂 Project Structure

```text
people-flow-detection-and-heatmap-visualization/
│
├── people_flow_detection.ipynb
│
├── results/
│   ├── people_flow_output.mp4
│   ├── people_flow_heatmap.png
│   └── people_flow_heatmap_overlay.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 📊 View the Results

After processing, the project generates:

- `people_flow_output.mp4` — Annotated video with bounding boxes, tracking IDs, trajectories, and IN/OUT counters.
- `people_flow_heatmap.png` — Standalone movement heatmap.
- `people_flow_heatmap_overlay.png` — Heatmap blended with the original video frame.

## 🏢 Applications

This type of computer vision system can be useful in:

- Shopping mall footfall analysis.
- Building entry and exit monitoring.
- Public space movement analysis.
- Crowd movement visualization.
- Retail traffic analysis.
- Smart surveillance systems.

## 🚀 Limitations & Future Improvements

This implementation is a practical starting point for people flow analysis. However, tracking errors, overlapping individuals, and missed detections can affect counting accuracy.

Some possible improvements include:

- Configurable counting lines and regions.
- More robust duplicate-count prevention.
- Improved tracking in crowded environments.
- Real-time camera stream support.
- Detailed movement analytics and reporting.
- Multiple-zone entry and exit monitoring.

## 🎓 Learning Outcomes

Through this project, I gained practical experience with:

- Applying pretrained YOLO models for object detection.
- Integrating ByteTrack for multi-object tracking.
- Working with bounding boxes and object trajectories.
- Implementing direction-based line-crossing logic.
- Processing and annotating video frames using OpenCV.
- Generating heatmaps for movement analysis.

## 🙏 Acknowledgement

The project uses a sample people-walking video from Roboflow Supervision:

[Sample People Walking Video](https://media.roboflow.com/supervision/video-examples/people-walking.mp4)

---

**🎯 Project Focus:** Developed as a hands-on computer vision project to explore object detection, tracking, people counting, and movement visualization using Python.
