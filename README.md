# AARTE-ADAPTIVE-AI-REALITY-TRUST-ENGINE
A multimodal framework for authenticating digital content and preventing AI-Driven misinformation
# AARTE – Adaptive AI Reality Trust Engine

A starter prototype based on the AARTE interim report.

## Current status
This repository contains a runnable **prototype scaffold** for secure file intake, SHA-256 hashing, basic metadata inspection, evidence recording, and weighted Trust Score fusion.

**Important:** The image, video, audio, and text detector functions are clearly marked baseline placeholders. They do not contain trained deepfake-detection models and must not be presented as validated AI detectors.

## Run
```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```
Open http://127.0.0.1:8000/docs

## Upload
Use `POST /analyze` with a file. The API returns the SHA-256 hash, available evidence, Trust Score, and coverage.

## Planned real-model integrations
- Image: EfficientNet-B0 + Grad-CAM
- Video: frame sampling + image detector + timestamps
- Audio: log-Mel spectrogram CNN
- Text: claim/evidence verification Transformer
- Metadata/provenance: ExifTool and C2PA verification

Do not upload private, copyrighted, or sensitive files without permission.
