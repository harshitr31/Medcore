# 🧠 MindPulse AI — Clinical Affective Telemetry Platform

MindPulse AI is an edge-focused, privacy-first mental health screening and journal analytics platform built for real-time risk mitigation, transparent sentiment evaluation, and multi-modal clinical telemetry.

---

## 🚀 Key Features & Innovations

### 1. 📝 Real-Time XAI Span Tagging
* Parses journal input using explainable NLP rules to highlight cognitive and emotional markers:
  * 🔴 **Absolute Language:** Highlights rigid cognitive patterns (*always*, *never*, *no one*, *every time*).
  * 🟡 **Somatic & Fatigue Signals:** Color-codes physical strain indicators (*exhausted*, *tired*, *drained*, *insomnia*).
  * 🟣 **Cognitive Distortion:** Pinpoints negative affective biases (*worthless*, *failure*, *disaster*, *ruined*).

### 2. 📋 Standardized Clinical Psychometrics
* **Automated Screening:** Built-in interactive calculators for standard 9-item PHQ-9 (Depression) and 7-item GAD-7 (Anxiety) inventories.
* **Clinical Export:** 1-Click HIPAA-compliant client reporting export.

### 3. 👁️ Edge Multimodal Telemetry
* **Audio Telemetry:** Client-side 40-band Mel-Spectrogram visualizer via AnalyserNode.
* **Visual Telemetry:** 3D Facial Mesh and FACS Action Unit tracking (AU1, AU4, AU12, AU15).

---

## 🛡️ Privacy & Edge Guardrails

* 🔒 **Zero Storage Policy:** Video and audio telemetry are processed exclusively in volatile client memory.
* ⚡ **Sub-Millisecond Interception:** Immediate local safety guardrails for acute crisis keywords.
* 💾 **Local DB Persistence:** Encrypted browser storage for journal entries and longitudinal scoring.

---

## 🛠️ Installation & Local Setup

### 1. Install Dependencies
`ash
pip install fastapi uvicorn scikit-learn numpy librosa soundfile torch jspdf
``n
### 2. Launch FastAPI Server
`ash
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000 --reload
``
