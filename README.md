# 🔐 Deepfake Detection Based Secure Google Meet Authentication System

**By Mohammed Sami A [723721104073]**
B.E. Computer Science & Engineering — Final Year Major Project
VSB College of Engineering Technical Campus, Coimbatore
Guide: Mrs. C.G. Ananthalakshmi, M.Tech
Submitted: May 2025

[![Patent](https://img.shields.io/badge/Patent-Pending-green)](https://ipindia.gov.in)
[![Status](https://img.shields.io/badge/Status-Completed-blue)]()
[![University](https://img.shields.io/badge/University-Anna%20University-red)]()

---

## 🏆 Intellectual Property

> ⚠️ **Indian Patent Filed**
> **Application No:** 202541034892
> **Date Filed:** 9th April 2025
> **Office:** Indian Patent Office — O/o CGPDTM
> **Status:** Patent Pending
> **Source code is protected under this patent and is not publicly
> available. Available upon request for academic or research purposes.**

---

## 📌 Project Overview

A real-time deepfake detection authentication system that prevents
identity impersonation in Google Meet virtual sessions.
Users are verified through Firebase Google Authentication followed
by an AI-powered deepfake detection module before gaining
access to any meeting session.

### 🎯 Why This Project Matters
Deepfake technology enables criminals to impersonate others
in video calls using AI-generated fake faces. This system
blocks such attempts in real time — protecting:

- 🧑‍💼 Remote job interviews from candidate fraud
- 🎓 Online examinations from impersonation
- 🏢 Confidential business meetings from infiltration
- 🪪 Remote KYC verification from identity theft

---

## 🎯 Problem Statement

Existing platforms like Google Meet rely only on
email/password authentication. They cannot detect if a
participant is using a deepfake video to impersonate someone.

### Drawbacks of Existing Systems
- ❌ No real-time face verification
- ❌ Vulnerable to deepfake video attacks
- ❌ No mandatory video authentication before joining
- ❌ Identity fraud possible with stolen credentials
- ❌ No detection of synthetic or AI-generated media

---

## 💡 Proposed Solution

A multi-step verification pipeline with 5 core modules:

---

## 🔄 5 Core Modules

### Module 1 — Firebase Google Authentication
- OAuth 2.0 Google Sign-In via Firebase
- Each email ID restricted to one-time use only
- Token validation and session management
- Prevents duplicate and unauthorized logins

### Module 2 — Google Meet Link Verification
- Validates Google Meet URL format
- Checks: `https://meet.google.com/xxx-xxx-xxx`
- Blocks fake, phishing or malformed links
- Only proceeds with verified meeting URLs

### Module 3 — Video Recording
- Real-time webcam capture using MediaRecorder API
- Automatic 10-second recording timer
- Manual stop option available
- Video preview before submission
- Supports MP4/WebM format

### Module 4 — Deepfake Detection
- Face extraction from video frames using OpenCV/Dlib
- CNN-based facial feature analysis
- Detects: blending artifacts, lighting inconsistencies,
  facial anomalies characteristic of synthetic media
- Classification output: **REAL ✅** or **FAKE ❌**
- Trained on industry-standard deepfake datasets

### Module 5 — Meeting Access Control
- REAL → Automatically redirects to Google Meet session
- FAKE → Blocks access + displays rejection message
- Logs all verification attempts
- Zero tolerance for unverified access

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| Frontend | React.js |
| Backend | Python (Flask) |
| Authentication | Firebase Google Auth (OAuth 2.0) |
| Deep Learning | TensorFlow, PyTorch, Keras |
| Computer Vision | OpenCV, Dlib |
| Database | Firebase Firestore |
| Video Capture | MediaRecorder API, WebRTC |
| ML Models | CNN, ResNet, Xception, EfficientNet |
| Development | VS Code, GitHub |
| OS Support | Windows 10 / Linux / macOS |

---

## 🧠 Deep Learning Models

| Model | Purpose |
|-------|---------|
| CNN (Custom) | Base deepfake classification |
| ResNet | Deep residual feature extraction |
| Xception | Depthwise separable convolution analysis |
| EfficientNet | Scalable and efficient detection |

### Detection Pipeline
1. **Frame Extraction** — Extract frames from uploaded video
2. **Face Detection** — Locate face regions using OpenCV/Dlib
3. **Feature Analysis** — Examine facial features and artifacts
4. **Classification** — Label as REAL or FAKE with confidence score
5. **Access Decision** — Grant or deny meeting access

---

## 📊 Training Datasets

| Dataset | Year | Description |
|---------|------|-------------|
| FaceForensics++ | 2019 | Manipulated facial video dataset |
| Celeb-DF | 2020 | High-quality celebrity deepfakes |
| DFDC | 2020 | DeepFake Detection Challenge Dataset |
| DeeperForensics-1.0 | 2020 | Large-scale deepfake dataset |

---

## 💻 System Requirements

### Hardware
- Processor: Intel Core i5 or higher
- RAM: 8 GB or higher
- Storage: 500 GB HDD/SSD
- Webcam: HD webcam (integrated or external)
- GPU: NVIDIA GTX 1050+ (optional, for faster processing)
- Network: High-speed internet connection

### Software
- OS: Windows 10 / Linux / macOS
- Browser: Google Chrome or any modern browser
- Python 3.x
- Node.js (for React frontend)
- Firebase account

---

## 📊 Testing Results

### Unit Testing
- ✅ Firebase Authentication — prevented duplicate logins
- ✅ Video Recording — stable across different durations
- ✅ Deepfake Detection — consistent accuracy across datasets

### Integration Testing
- ✅ End-to-end flow from login to Google Meet access
- ✅ Error handling for invalid inputs and formats
- ✅ Negative testing confirmed fake uploads blocked

### Performance Testing
- ✅ Processing optimised using pre-trained models
- ✅ Load tested with multiple simultaneous users
- ✅ Maintained stability under peak usage

### Security Testing
- ✅ Firebase prevents multiple logins per email
- ✅ Tested against SQL injection and XSS attacks
- ✅ Penetration testing showed strong resilience
- ✅ HTTPS enforced + token-based authentication

---

## 🌍 Real-World Use Cases

| Use Case | Benefit |
|----------|---------|
| Job Interviews | Verify candidate is who they claim to be |
| Online Exams | Ensure registered student is present |
| Corporate Meetings | Prevent impersonation in sensitive calls |
| Remote KYC | Validate customer identity for online services |
| HR Onboarding | Verify remote employee identity |

---

## 🔮 Future Enhancements
- Faster deepfake analysis with transformer-based models
- Support for Zoom and Microsoft Teams
- Mobile application (iOS and Android)
- Improved accuracy with advanced attention mechanisms
- Multi-language support

---

## 📚 Key Academic References
- Rossler et al. (2019) — FaceForensics++ — ICCV
- Li et al. (2020) — Celeb-DF — CVPR
- Dolhansky et al. (2020) — DFDC Dataset
- He et al. (2016) — Deep Residual Learning (ResNet) — CVPR
- Chollet (2017) — Xception Architecture — CVPR
- Tan & Le (2019) — EfficientNet — ICML
- Afchar et al. (2018) — MesoNet — IEEE WIFS

---

## 🎓 Academic Details

| Detail | Info |
|--------|------|
| Institution | VSB College of Engineering Technical Campus |
| University | Anna University |
| Department | Computer Science & Engineering |
| Degree | Bachelor of Engineering |
| CGPA | 8.24 |
| Academic Year | 2021 – 2025 |
| Submitted | May 2025 |
| Guide | Mrs. C.G. Ananthalakshmi, M.Tech |
| Team | Sanjairaj S, Suryanarayanan Rao N.P, Mohammed Sami A |

---

## ⚠️ Code Availability

This project has a filed **Indian Patent**
**Application No: 202541034892**
**Filed: 09/04/2025**
**Office: Indian Patent Office (O/o CGPDTM)**

Source code is **not publicly available** to protect
Intellectual Property Rights.
Available upon request for **academic or research purposes only.**
Contact: mohammedsami7303@gmail.com

---

*This project contributes to strengthening cybersecurity in
digital interactions, offering an effective solution against
deepfake-based impersonation threats in virtual environments.*