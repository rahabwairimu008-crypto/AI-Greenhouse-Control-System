# Smart Greenhouse Decision Support System

This repository contains a **rule-based AI system** that simulates real-time decision-making for irrigation, shading, and environmental risk alerts in a smart greenhouse.  

The system uses hourly sensor data and fuzzy logic thresholds to emulate human-like reasoning, providing automated decisions and dashboard suggestions.

---

##  Features
- **Sensor Input Simulation** – generates random values for temperature, humidity, light intensity, soil moisture, and CO₂ levels.  
- **Watering Decision Logic** – decides when to start, skip, or adjust watering.  
- **Shading Decision Logic** – controls greenhouse shades based on light intensity.  
- **Risk Alert Logic** – raises alerts when multiple environmental risks occur.  
- **Dashboard Analytics** – calculates moving averages and provides watering recommendations.  

---

## How to Run
Clone the repository and run the Python script:

```bash
python greenhouse_system.py
