# Krishi Sakha (ಕೃಷಿಸಖ) – Soil's Voice for the Farmer

A comprehensive agricultural IoT management system integrating ESP32 sensors, machine learning, satellite monitoring, smart irrigation, live mandi prices, agricultural news, and farmer-labour marketplace. Built for real-time, production-ready agricultural decision support.

## 🌟 Features

### 👨‍🌾 Farmer Interface
- **Real-time IoT Sensor Monitoring:**
  - Live ESP32 sensor data (temperature, humidity, soil moisture, pH, rainfall)
  - 24-hour rolling average aggregation for ML predictions
  - Exponential weighted averages for accurate trend analysis
  - Auto-refresh dashboard with WebSocket updates
  - Historical data visualization with interactive charts
- **🛰️ Satellite Monitoring:**
  - NDVI (Normalized Difference Vegetation Index) crop health analysis
  - Sentinel-2 satellite imagery integration via Sentinel Hub API
  - Smart sensor placement recommendations based on field zones
  - Interactive Leaflet maps with field boundaries and sensor locations
  - Zone-based health scoring (healthy/moderate/stressed areas)
- **🤖 ML-Powered Predictions:**
  - Market-aware crop recommendation (Random Forest - 90.40% accuracy)
  - Uses both real-time AND aggregated sensor data
  - Disease risk prediction with preventive measures
  - Yield prediction with revenue estimation
  - Profitability scoring for alternative crops
  - Supply status indicators (oversupply/opportunity/balanced)
- **💧 Smart Irrigation:**
  - Automated irrigation scheduling based on soil moisture
  - Soil moisture-based water application recommendations
  - Water usage optimization for sustainability
  - Schedule management with timing suggestions
- **🧪 Fertilizer Optimization:**
  - NPK (Nitrogen-Phosphorus-Potassium) recommendations
  - Soil and crop-specific fertilizer suggestions
  - Application timing and quantity guidance
- **🔍 Field Management:**
  - Register fields via survey number lookup
  - GPS-based field registration with coordinates
  - Manual field entry with address
  - Automatic soil type detection from coordinates
  - Crop locking mechanism for season planning
  - Field boundary visualization on interactive maps
- **👷 Labour Marketplace:**
  - Find nearby labour agents with distance-based search
  - Filter by service type (plowing, sowing, spraying, harvesting, etc.)
  - Search radius up to 100km with real-time distance calculation
  - View agent ratings, experience, and equipment availability
  - Request services with preferred date/time
  - Track request status (pending/accepted/completed/cancelled)
  - Contact details exchange upon acceptance
  - Get directions to agent location
- **📈 Live Mandi Prices:**
  - Real-time AGMARKNET API integration (Government of India)
  - 11,251+ cached price records for Karnataka APMCs
  - 24-hour cache strategy for reliability
  - Graceful fallback when government API unavailable
  - Historical price trends and market analysis
  - Multi-crop price comparison
- **📰 Agricultural News:**
  - Bilingual news (English/Kannada - ಕನ್ನಡ)
  - Daily auto-updating content with date-based variations
  - Categories: Market updates, Weather, Crops, Government schemes, Alerts
  - External links to official sources (AGMARKNET, IMD, PM-KISAN)
  - Auto-refresh on language switch
- **🔔 Notifications:**
  - Real-time alerts for service requests
  - Weather condition notifications
  - Crop health alerts from satellite analysis
- **📊 Analytics:**
  - Historical sensor data visualization
  - Interactive charts with Recharts library
  - Time-series analysis of environmental conditions
- **🌐 Bilingual Support:**
  - Full English/Kannada (ಕನ್ನಡ) language switching
  - Translation for all UI elements
  - Language-aware news and content

### 👷 Labour Agent Interface
- **Profile Management:** Set services offered, hourly rate, experience, equipment
- **Service Requests:** View, accept, or reject incoming farmer requests
- **Active Jobs:** Manage ongoing work with farmer contact details
- **Earnings Tracking:** Monitor completed jobs and total earnings
- **Real-time Notifications:** Instant alerts for new service requests

## 🛠️ Tech Stack

### Backend
- Node.js + Express.js
- MongoDB (Mongoose ODM)
- Socket.io (real-time updates)
- Python (ML models, satellite processing)
- JWT authentication
- Bcrypt (password hashing)
- Geolib (distance calculations)
- Scikit-learn (Random Forest ML model)
- Sentinel Hub API (satellite imagery)
- Rasterio (geospatial data processing)
- AGMARKNET API (Government of India mandi prices)

### Frontend
- React 18 + Vite
- React Router v6
- Tailwind CSS
- Axios (HTTP client)
- Socket.io Client (WebSocket)
- React Hot Toast (notifications)
- Recharts (data visualization)
- Lucide React (icons)
- Leaflet (interactive maps)
- React-Leaflet (map components)

### IoT Hardware
- ESP32 microcontroller
- DHT22 (temperature & humidity sensor)
- Soil moisture sensor
- pH sensor
- Rain sensor
- WiFi connectivity for real-time data transmission

## 🤖 Machine Learning Model

### Model Architecture
- **Algorithm:** Random Forest Classifier
- **Number of Trees:** 2,000
- **Maximum Depth:** Unlimited
- **Criterion:** Entropy
- **Class Weighting:** Balanced

### Dataset Information

| Parameter | Value |
| :--- | :--- |
| Total Samples | 11,500 |
| Training Samples | 9,200 (80%) |
| Testing Samples | 2,300 (20%) |
| Number of Crops | 22 |
| Original Features | 5 |
| Engineered Features | 6 |
| Total Features | 11 |

### Features Used
**Original Sensor Inputs:**
1. Temperature (°C)
2. Humidity (%)
3. Soil Moisture (%)
4. pH (0-14)
5. Rainfall (mm)

**Engineered Features:**
1. `temp_humidity` – Temperature × Humidity interaction
2. `temp_rainfall` – Temperature × Rainfall interaction
3. `moisture_ph` – Soil Moisture × pH interaction
4. `humidity_moisture` – Humidity × Soil Moisture interaction
5. `temp_range` – Temperature squared
6. `water_availability` – Average of Soil Moisture and Rainfall

### Model Performance

| Metric | Value |
| :--- | :--- |
| Training Accuracy (OOB) | 89.83% |
| Testing Accuracy | 90.40% |
| Cross-validation | 89.90% (±0.36%) |

### Supported Crops (22)
Apple, Banana, Blackgram, Chickpea, Coconut, Coffee, Cotton, Grapes, Jute, Kidneybeans, Lentil, Maize, Mango, Mothbeans, Mungbean, Muskmelon, Orange, Papaya, Pigeonpeas, Pomegranate, Rice, Watermelon

### Top Feature Importance
1. **Humidity-Moisture Interaction:** 13.20%
2. **Water Availability:** 12.46%
3. **Rainfall:** 12.10%
4. **Humidity:** 11.77%
5. **Temperature:** 8.66%

### Data Sources
- **Crop Parameters:** Indian Council of Agricultural Research (ICAR)
- **Market Data:** AGMARKNET Portal (https://agmarknet.gov.in)
- **Government API:** data.gov.in Open Data Platform

## 📦 Installation

### Prerequisites
- Node.js 16.20.2 or higher
- MongoDB 5.0+ installed and running
- Python 3.8+ (for ML models)
- npm or yarn
- ESP32 device (optional, for live sensor data)

### Backend Setup
1. Navigate to backend folder:
```bash
cd backend
