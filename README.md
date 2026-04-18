⚡ ElectroGuard — Intelligent Electricity Theft Detection System

📌 Overview

Electricity theft causes major losses and poor power quality. Traditional systems use fixed thresholds, which often fail to distinguish between real theft and normal variations.

ElectroGuard solves this using:

📡 Multi-point current sensing

🧠 Fuzzy logic decision-making

📍 Triangulation for theft location

All powered by a low-cost ESP32-based system with a built-in live dashboard.

🚀 Key Features

Real-time monitoring of current & voltage

Intelligent theft detection using fuzzy logic

Location estimation of theft (in meters)

4-level alert system (NORMAL → CRITICAL)

Live dashboard (no internet required)

Offline simulation mode for demos

⚙️ How It Works

1️⃣ Data Collection

3 × ACS712 → Current at different nodes

1 × ZMPT101B → Voltage at source

ESP32 reads values every 2 seconds

2️⃣ Fuzzy Logic Engine 🧠

Inputs:

Current imbalance (%)

Voltage drop (%)

Time of day

Output:

Theft probability (0–100%)

Example rules:

HIGH imbalance + SEVERE voltage drop → 🔴 High probability

LOW imbalance + NORMAL voltage → 🟢 Low probability

3️⃣ Triangulation 📍

Compares current between nodes

Subtracts normal line losses

Identifies abnormal drop

Estimates theft location in meters


🚨 Alert Levels
| Level       | Probability | Meaning        |
| ----------- | ----------- | -------------- |
| 🟢 NORMAL   | 0–27%       | No issue       |
| 🔵 MONITOR  | 28–49%      | Slight anomaly |
| 🟠 URGENT   | 50–74%      | Suspicious     |
| 🔴 CRITICAL | 75–100%     | Theft likely   |

🔧 Hardware Required
| Component               | Qty   |
| ----------------------- | ----- |
| ESP32 DevKit V1         | 1     |
| ACS712 Current Sensor   | 3     |
| ZMPT101B Voltage Sensor | 1     |
| Breadboard + Wires      | 1 set |
