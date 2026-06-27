# ⚡ Power System Fault Detection using 1D CNN + Attention

An AI-powered fault detection system for high-voltage transmission lines that classifies electrical faults using voltage and current waveform data.  
This project uses **Deep Learning (1D CNN + Attention Mechanism)** to detect faults in noisy time-series signals and integrates **Explainable AI (XAI)** techniques such as **Attention Visualization, Grad-CAM, and SHAP** for model interpretability.

---

## 📌 Problem Statement

Power transmission systems are vulnerable to faults such as:

- Short Circuits
- Ground Faults
- Overloads
- Line-to-Line Faults

Delayed fault detection can cause:

- Equipment damage  
- Power outages  
- Safety hazards  
- High maintenance costs  

Traditional rule-based fault detection methods struggle with noisy real-world sensor data.  
This project leverages deep learning to provide **fast, accurate, and scalable fault classification**.

---

## 🎯 Objective

Develop an optimized deep learning model that can:

✔ Detect transmission line faults from sensor waveform data  
✔ Classify multiple fault categories accurately  
✔ Handle noisy real-world signals  
✔ Provide model explainability using XAI  
✔ Be deployable on edge devices for real-time monitoring  

---

## 📂 Dataset

Dataset consists of high-frequency sensor readings from power systems:

### Input Features
Current signals:
- Ia
- Ib
- Ic

Voltage signals:
- Va
- Vb
- Vc

### Fault Classes
- Normal
- LG Fault
- LL Fault
- LLG Fault
- LLL Fault
- LLLG Fault

Dataset contains **7861 samples** with waveform sequences used for time-series learning.

---

## 🧠 Model Architecture

### 1. Baseline Model — 1D CNN
Architecture:

```text
Input
 → Conv1D (64 filters)
 → MaxPooling
 → Conv1D (128 filters)
 → MaxPooling
 → Flatten
 → Dense (64)
 → Dropout
 → Softmax
```

Why 1D CNN?
- Perfect for sequential waveform data
- Detects local spikes and anomalies
- No manual feature engineering required

---

### 2. Improved Model — CNN + Attention
Architecture:

```text
Input
 → Conv1D
 → MaxPooling
 → Conv1D
 → MaxPooling
 → Attention Layer
 → Flatten
 → Dense
 → Softmax
```

Why Attention?
Electrical faults often occur during short critical intervals.

The attention mechanism helps the model:
- Focus on important timesteps
- Ignore irrelevant noise
- Improve interpretability

---

## 🔍 Exploratory Data Analysis

Performed:

- Class distribution analysis
- Outlier detection
- Signal waveform visualization
- Voltage imbalance analysis
- Current imbalance analysis
- Data scaling and preprocessing

Sliding window technique used:

- Window size = 50
- Step size = 10

---

## ⚙ Tech Stack

### Languages
- Python

### Libraries
- NumPy
- Pandas
- Matplotlib
- Seaborn
- TensorFlow / Keras
- Scikit-learn
- SHAP
- TensorFlow Model Optimization

---

## 📈 Model Performance

| Model | Test Accuracy |
|------|---------------|
| 1D CNN | ~60% |
| CNN + Attention | ~80% |

### Key Observation
Adding attention improved classification significantly, especially for overlapping fault classes.

---

## 🧪 Evaluation Metrics

Used:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

Visualization:
- Training curves
- Validation curves
- Confusion matrix heatmaps

---

# Explainable AI (XAI)

This project includes advanced interpretability techniques.

---

## 1️⃣ Attention Weight Visualization

Shows which timesteps were most important for fault prediction.

Benefits:
- Better trust in AI decisions
- Helps engineers inspect anomalies

---

## 2️⃣ Grad-CAM for 1D CNN

Used to visualize which regions of waveform influenced predictions.

Highlights:
- Important fault regions
- Spike-based anomalies
- Temporal activation zones

---

## 3️⃣ SHAP Feature Importance

SHAP explains feature contribution for each prediction.

Used to determine importance of:
- Ia
- Ib
- Ic
- Va
- Vb
- Vc

Provides:
- Global feature importance
- Per-class feature contribution
- Sample-wise explanation

---

## 📡 Real-Time Sensor Integration

Simulated live sensor API for real-time monitoring.

Features:
- Stream incoming waveform data
- Predict faults instantly
- Show confidence score
- Trigger alerts

Example output:

```text
⚡ Alert Status: FAULT DETECTED
Prediction: LLG Fault (96.2%)
```

---

## 📊 Interactive Dashboard

Dashboard supports:

- Live signal visualization
- Fault prediction display
- Confidence score
- Sample-wise analysis
- Engineer-friendly monitoring

Useful for:
- Substations
- SCADA systems
- Smart grids

---

## 🚀 Model Optimization for Deployment

To enable edge deployment, model was optimized using:

### Quantization
Converts:
- float32 → int8

Benefits:
- Smaller model size
- Faster inference
- Lower power consumption

### Pruning
Removes less important weights.

Benefits:
- Reduced computation
- Faster deployment

---

## Edge Deployment Targets

Compatible with:
- Raspberry Pi
- ARM devices
- Microcontrollers
- Smart relays
- IoT edge devices

---

## 🌍 Real-World Applications

- Smart power grids  
- Fault monitoring systems  
- Industrial substations  
- Predictive maintenance  
- Electrical safety monitoring  

---

## Key Findings

- 1D CNN effectively captures waveform anomalies
- Attention improves classification performance
- XAI improves interpretability
- Edge AI enables scalable deployment
- Quantization reduces model size by ~90%

---

## Future Improvements

- Train on real ABB sensor data
- Improve minority fault detection
- Integrate cloud monitoring dashboard
- Add anomaly forecasting
- Deploy on actual embedded hardware

---

## Repository Structure

```text
Power-System-Fault-Detection/
│
├── data/
├── notebooks/
├── models/
├── dashboard/
├── README.md
└── requirements.txt
```

---

## Installation

```bash
git clone <your-repo-link>
cd Power-System-Fault-Detection
pip install -r requirements.txt
```

---

## Run Project

```bash
python app.py
```

or run Jupyter notebook:

```bash
jupyter notebook
```

---

## Conclusion

This project demonstrates how AI can improve electrical fault detection by combining:

- Deep Learning  
- Explainable AI  
- Real-Time Monitoring  
- Edge Deployment  

The proposed **CNN + Attention architecture** offers a practical and scalable solution for modern intelligent power systems.

---

## 👩‍💻 Author

**Aayushi Sud**  
B.Tech Computer Engineering  
AI/ML Enthusiast | Deep Learning | Explainable AI
