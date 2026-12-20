# CAMPUS SPARK

An AI-powered **Smart Waste Management Digital Twin** built with **Streamlit**, **YOLO Computer Vision**, and **Google Gemini Generative AI**. It classifies waste items in real time, tracks fill levels across 6 dedicated smart bins + a master Fleet Average gauge, optimizes collection routes, and generates downloadable executive sustainability reports (PDF, Markdown, and CSV).

---

## ✨ Key Features

- **👁️ Real-Time Computer Vision Waste Detection**
  - Supports **Live Camera Stream (OpenCV)**, **Instant Snapshot (Webcam / Image Upload)**, and **WebRTC Browser Stream**.
  - Lazy-loaded **YOLO11n / YOLO-World** model for fast dashboard startup and real-time bounding-box classification.
  - Automatically routes detected items to the right bin with immediate telemetry updates.

- **🧭 7 Circular Speedometer IoT Gauges**
  - Live SVG speedometer dials with dynamic needles, fill percentages, item counts, weight estimates (`kg`), and status badges (`Optimal`, `Filling`, `Critical`).
  - Tracks **6 dedicated waste streams** + **1 overall Fleet Average** gauge:
    - 🔵 **Plastic Bin** (Main Cafeteria)
    - 📦 **Paper & Cardboard** (Academic Library)
    - 🥫 **Metal Bin** (Food Court)
    - ⚡ **Electronics / E-Waste** (Tech Lab 3)
    - ☣️ **Medical & Hazardous** (Campus Infirmary)
    - 🍏 **Organic / Food Waste** (Dining Hall)
    - 🌐 **Fleet Average** (Combined fleet fill overview)

- **🚨 Smart Overflow Alerts (≥ 75% Threshold)**
  - Triggers instant pop-up alert banners and toast notifications when any bin reaches 75% capacity, with one-click alert dismissal and bin-emptying controls.

- **📈 Interactive Usage Graphs & Telemetry**
  - Visualizes current fill percentages, total items disposed per bin, waste category distribution, and disposal activity timelines.
  - Full audit log and persistent CSV telemetry stored per bin under `DataItems/`.

- **🚚 Dynamic Fleet Logistics & Route Optimizer**
  - Automatically plans priority collection routes based on real-time bin thresholds and calculates distance saved (`km`), fuel saved (`L`), and net CO₂ avoided (`kg`).

- **📑 One-Click AI Monthly Sustainability Reports**
  - Generates executive summaries, actionable recommendations, and municipal dispatch plans using **Google Gemini (`gemini-2.5-flash`)** with an automatic built-in heuristic fallback when no API key is configured.
  - Exportable directly from the top bar as **PDF (ReportLab)**, **Markdown (`.md`)**, or **CSV Telemetry (`.csv`)**.

- **💬 GenAI WasteTwin Copilot**
  - Interactive chat assistant that answers real-time questions about waste segregation rules, current bin levels, e-waste handling, and collection logistics.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend & Dashboard** | Streamlit, Custom Cybernetic CSS/SVG Gauges, HTML5 Canvas |
| **Computer Vision** | Ultralytics YOLO (`yolo11n.pt` / `yolov8s-world.pt`), OpenCV, `streamlit-webrtc` |
| **Generative AI** | Google GenAI SDK (`google-genai` / Gemini 2.5 Flash) + Heuristic Fallback Engine |
| **Data & Reporting** | Pandas, NumPy, ReportLab (PDF), CSV Persistence |

---

## 📂 Project Structure

```text
Code-Clash_2.0/
├── main.py                     # Main Streamlit Digital Twin dashboard
├── app/
│   ├── DigitalTwinState.py     # Core 6-bin Digital Twin engine & route optimizer
│   └── report_generator.py     # Certified PDF & Markdown report generator
├── model/
│   └── Bin.py                  # Smart Bin virtual model & weight/capacity logic
├── data/
│   └── DataManager.py          # CSV telemetry persistence & 7-day demo dataset loader
├── generative_ai/
│   └── AI.py                   # Gemini GenAI integration & WasteTwin Copilot
├── visual/
│   └── waste_detector.py       # Computer vision helper module
├── DataItems/                  # Per-bin CSV telemetry storage
├── yolo11n.pt                  # Lightweight YOLO11n model weights
├── requirements.txt            # Python dependencies
└── run_streamlit.bat           # Windows one-click launcher
```

---

## 🚀 Getting Started

### 1. Prerequisites
- **Python 3.10+**
- A working webcam (for Live Camera / Snapshot modes)
- *(Optional)* A [Google AI Studio](https://aistudio.google.com/) **Gemini API Key** for live LLM reports and chat (the app works out-of-the-box without a key via its built-in heuristic AI engine).

### 2. Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd Code-Clash_2.0

# Create and activate a virtual environment
python -m venv .venv

# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Optional Environment Configuration
Create a `.env` file in the project root (or paste your key directly in the app sidebar):

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

### 4. Run the Application

```bash
streamlit run main.py
```

Or on **Windows**, simply double-click:
```bash
run_streamlit.bat
```


## 🧪 Demo Controls (Sidebar)

- **Quick Deposit Bar (Top):** Simulate depositing sample items (e.g., Plastic Water Bottle, Lithium Battery, Medical Mask, Banana Peel) directly into the Digital Twin.
- **Load Benchmark Data (7-Day):** Populates a verified multi-day sample dataset for demonstrating charts, route optimization, and PDF reports.
- **Reset All 6 Bins to 0%:** Clears all in-memory state and CSV logs back to a clean baseline.

---

## 📄 License

This project was built for **Code Clash 2.0** (Smart Waste Management Digital Twin — Computer Vision + IoT Digital Twin + GenAI). Renamed as campus spark.
