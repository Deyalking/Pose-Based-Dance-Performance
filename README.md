Pose-Based Dance Performance Evaluation Using Computer Vision and Temporal Alignment
📌 Overview

This project presents a computer vision system for evaluating dance performance accuracy by comparing a reference performance with a user attempt.
Using pose estimation and Dynamic Time Warping (DTW), the system aligns movements performed at different speeds and computes joint-level deviations to generate an overall similarity score and actionable feedback.

🎯 Motivation

Dance performance represents a high-precision, discipline-driven activity where timing, posture, and coordination are critical.
Inspired by professional dance training environments, this project explores how AI and computer vision can support performance analysis, training feedback, and skill improvement.

⚙️ Methodology
1. Pose Estimation
2. Normalization
3. Feature Extraction
4. Temporal Alignment
5. Scoring & Feedback

Pose Estimation

MediaPipe Pose is used to extract 33 body landmarks per frame.

Normalization

Landmarks are normalized using hip-center translation and shoulder-width scaling.

Feature Extraction

Joint angles are computed for elbows, shoulders, hips, and knees.

Temporal Alignment

Dynamic Time Warping (DTW) aligns reference and attempt sequences with different speeds.

Scoring & Feedback

An overall similarity score (0–100) is computed.

The system identifies joints and moments with the highest deviation.

📊 Results

Overall similarity score: 48.9 / 100

Highest deviation joints:

Right Shoulder

Left Shoulder

Right Elbow

Knees

These results highlight posture and upper-body timing mismatches as the main areas for improvement.

🚧 Limitations

Performance depends on camera angle, lighting, and visibility.

Occlusions and loose clothing may affect pose accuracy.

The current system assumes a fixed camera position.

🔮 Future Work

Real-time feedback for live training

Automatic textual coaching suggestions

Support for multi-view camera setups

Model-based pose estimation for higher robustness

🛠️ Tech Stack

Python

MediaPipe

OpenCV

NumPy

The system provides interpretable metrics that highlight both temporal and spatial movement errors.

👤 Author

Omar Aloweidi
Artificial Intelligence student
Focus: Computer Vision, Applied AI, Performance Analysis
