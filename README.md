# AI-Based Intelligent Video Surveillance Platform

An end-to-end intelligent video analytics system designed for automated park safety and activity monitoring. This system utilizes a dual-stream architecture to classify human behavior while simultaneously evaluating environmental hazards.

>  **Repository Note:** In compliance with project ownership safeguards and intellectual property guidelines, the raw source code (`.py` scripts) and trained model weights (`.pkl`) are hosted in a private repository. Full access to the codebase can be provided to recruiters or technical reviewers upon request.

---

##  Tech Stack & Architecture
- **Backend Framework:** Python, Flask, SQLite
- **Computer Vision & AI:** MediaPipe (Skeletal Pose Tracking), Hugging Face Vision Transformers (ViT Base), OpenCV
- **Machine Learning Logic:** Random Forest Classifier (for pose coordinate evaluation)

---

##  System Engineering & Implementation Details

### 1. Dual-Stream Processing
- **Human Activity Stream:** Built a custom activity recognition model from scratch. Curated and preprocessed a raw image/video dataset from public internet sources via OpenCV, using MediaPipe to map 3D skeletal landmark coordinates for feature extraction.
- **Environmental Hazard Stream:** Integrated a pre-trained Hugging Face Vision Transformer (ViT) to perform macro-level scene analysis, scanning for environmental risks beyond human pose factors.

### 2. Compute Optimization (Performance Tuning)
- To handle real-time video frames without heavy GPU dependency, I engineered a **Multi-Rate Frame Skipping Algorithm**. This optimized backend inference time to **~28ms per frame** and reduced overall CPU utilization by **over 80%**, ensuring system stability.

### 3. Frontend Dashboard
- Leveraged Claude.ai to design a clean, responsive web interface that overlays AI-generated bounding boxes, pose markers, and real-time safety status alerts over live video streams.

---

## Core Performance Metrics
- **Activity Classification Accuracy:** ~86% (F1-Score: 0.84)
- **Hazard Detection Accuracy:** ~81.2% (Top-1 Accuracy via ViT Base)
- **Inference Latency:** Real-time throughput achieved at ~28ms/frame.