# Root-sync# ROOTSYNC – AI-Powered Predictive Plant Care System

Growing Smarter. Caring Automatically.

A runnable academic prototype based on the supplied ROOTSYNC concept: sensor readings → ESP32/Wi-Fi → AI moisture forecast → irrigation recommendation.

## Features
- Soil moisture, temperature, humidity and light readings
- Demo mode; no hardware required
- Random Forest model predicts soil moisture after 6 hours
- Flask API and browser dashboard
- Optional ESP32 firmware example

> The included sample data is synthetic and illustrative. Calibrate sensors and validate predictions using real plant-specific readings before relying on automated watering.

## Run
Python 3.10+:
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python train_model.py
python app.py
```
Open http://127.0.0.1:5000

## API
- `GET /api/status`
- `POST /api/simulate`
- `POST /api/readings` with JSON keys `soil_moisture`, `temperature`, `humidity`, `light`
- `POST /api/pump` with `{"on": true}` or `{"on": false}` (dashboard demo state only)

Example:
```bash
curl -X POST http://127.0.0.1:5000/api/readings -H "Content-Type: application/json" -d '{"soil_moisture":42,"temperature":29,"humidity":60,"light":650}'
```

## Hardware example
- Capacitive soil moisture analog output → ESP32 GPIO 34
- DHT22 data → GPIO 4
- Relay input → GPIO 26
- Optional analog light sensor → GPIO 35

Never connect a pump directly to an ESP32 GPIO. Use a correctly rated relay/MOSFET driver and separate pump supply. Test safely with the pump disconnected first. Check relay active level and calibrate dry/wet sensor values.

## GitHub
Create a repository named `ROOTSYNC-AI-Predictive-Plant-Care`, extract this ZIP, upload its contents to the repository root, and commit as `Initial ROOTSYNC project`.

## Notes
The ESP32 sketch posts readings to the Flask server. It leaves the physical pump OFF as a safe default; validate a control policy and hardware before enabling unattended operation.