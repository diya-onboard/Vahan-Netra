VAHAN NETRA

AI-Powered Multi-Camera Vehicle Tracking & Urban Traffic Analytics

VAHAN NETRA is an intelligent vehicle tracking and traffic analytics system designed to identify vehicles across multiple CCTV cameras using Automatic Number Plate Recognition (ANPR) and Optical Character Recognition (OCR).

It aims to reconstruct vehicle trajectories, analyze traffic movement, identify unusual patterns, and provide actionable insights through a centralized dashboard.

Problem Statement

Traditional traffic surveillance systems operate independently, making it difficult to track vehicles across multiple camera locations.

VAHAN NETRA aims to connect these surveillance points and provide a unified view of vehicle movement across a city.

Key Features

- Automatic Number Plate Recognition: Identifies vehicle registration numbers from CCTV footage.
- OCR-Based Extraction: Extracts registration characters using image processing and Tesseract OCR.
- Multi-Camera Tracking: Connects vehicle sightings across different camera locations.
- Trajectory Reconstruction: Builds vehicle movement timelines using timestamps and camera information.
- Traffic Analytics: Analyzes vehicle movement and identifies unusual travel patterns.
- Anomaly Detection: Flags potentially suspicious movement patterns and impossible travel times.
- Fallback Re-identification: Uses available vehicle characteristics and temporal information when plate recognition is unsuccessful.
- Analytics Dashboard: Presents vehicle movement, traffic patterns, and insights.

⚙️ How It Works

1. CCTV Input – Receives vehicle footage from multiple camera sources.
2. Image Processing – Uses OpenCV techniques to locate and preprocess number plates.
3. Number Plate Recognition – Applies OCR to extract registration numbers.
4. Plate Normalization – Handles common character recognition variations.
5. Vehicle Tracking – Associates sightings using plate numbers, camera IDs, and timestamps.
6. Anomaly Analysis – Identifies unusual movement patterns and travel times.
7. Visualization – Displays tracking information and analytics through a dashboard.

Tech Stack

Programming Languages

"Python" (https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
"JavaScript" (https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

Computer Vision & OCR

"OpenCV" (https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
"Tesseract" (https://img.shields.io/badge/Tesseract_OCR-4285F4?style=for-the-badge)

Development Tools

"Git" (https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
"GitHub" (https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

Current Implementation Scope

The current prototype uses classical computer vision techniques, image preprocessing, Tesseract OCR, number plate validation, and rule-based tracking and anomaly analysis.

Recognition is currently best suited to clear, front-facing number plates. Angled plates, motion blur, and difficult lighting conditions remain challenging.

Potential Applications

- Smart city traffic management
- Vehicle movement monitoring
- Traffic pattern analysis
- Surveillance and investigation support
- Identification of unusual vehicle movement

 Vision

To build a scalable, intelligent, city-wide vehicle tracking ecosystem that transforms independent CCTV cameras into a connected urban traffic intelligence network.
VAHAN NETRA | Smart Automation | SIH 2026

Connecting cameras. Tracking journeys. Enabling smarter cities.
