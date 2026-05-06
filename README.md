# 🌍 Hybrid Climate Risk Prediction System

## 📌 Project Overview

This project presents a Hybrid LSTM-GNN based Climate Risk Prediction System for real-time heatwave and flood forecasting across Indian cities.

The system combines:

- LSTM (Long Short-Term Memory) for temporal weather sequence learning
- GNN (Graph Neural Network) for spatial state relationship learning

The model predicts:

- 🔥 Heatwave Risk
- 🌊 Flood Risk
- ⚠ Overall Climate Risk

using live weather data fetched through API integration.

---

## 🚀 Features

- Real-time weather fetching
- Hybrid LSTM + GNN architecture
- Spatial climate dependency learning
- Temporal weather forecasting
- Interactive Gradio dashboard
- Live risk prediction
- Flood and heatwave analysis

---

## 🧠 Technologies Used

- Python
- PyTorch
- TensorFlow/Keras
- PyTorch Geometric
- Gradio
- OpenWeather API
- NumPy
- Pandas

---

## 📊 Model Architecture

- LSTM for temporal sequence analysis
- GCNConv layers for spatial graph learning
- Feature fusion using dense neural layers

---

## 🗺 Graph Representation

Indian states are modeled as graph nodes with neighboring-state edges to capture spatial climate influence.

---

## 📷 Dashboard Preview

(Add screenshots here)

---

## ▶ How to Run

### Install Dependencies

```bash
pip install -r requirements.txt
