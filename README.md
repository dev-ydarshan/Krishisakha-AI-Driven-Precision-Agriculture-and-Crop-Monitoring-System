# 🌱 Krishi Sakha – Soil's Voice for the Farmer

### An Intelligent IoT-Based Smart Agriculture Management System

Krishi Sakha is a comprehensive smart agriculture platform that integrates **Internet of Things (IoT), Machine Learning (ML), Satellite Monitoring, Smart Irrigation, and Real-Time Market Information** to help farmers make better agricultural decisions.

The system collects real-time agricultural data using ESP32 sensors, analyzes soil and environmental conditions using Machine Learning, monitors crop health through satellite imagery, provides fertilizer and irrigation recommendations, and connects farmers with agricultural labour service providers.

It also provides live mandi prices, agricultural news, notifications, and bilingual support in English and Kannada.

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Problem Statement](#-problem-statement)
3. [Objectives](#-objectives)
4. [Key Features](#-key-features)
5. [Project Modules](#-project-modules)
6. [System Architecture](#-system-architecture)
7. [Technology Stack](#-technology-stack)
8. [Machine Learning Model](#-machine-learning-model)
9. [Dataset Information](#-dataset-information)
10. [Project Structure](#-project-structure)
11. [Installation and Setup](#-installation-and-setup)
12. [Environment Configuration](#-environment-configuration)
13. [ESP32 Hardware Setup](#-esp32-hardware-setup)
14. [Application Workflow](#-application-workflow)
15. [API Documentation](#-api-documentation)
16. [Real-Time Communication](#-real-time-communication)
17. [Database Management](#-database-management)
18. [Testing](#-testing)
19. [Deployment](#-deployment)
20. [Implemented Features](#-implemented-features)
21. [Future Enhancements](#-future-enhancements)
22. [Data Sources](#-data-sources)
23. [License](#-license)
24. [Acknowledgements](#-acknowledgements)
25. [Support](#-support)

---

## 🌾 Project Overview

Agriculture is one of the most important sectors, but farmers face several challenges related to soil monitoring, crop selection, irrigation, crop diseases, market prices, and labour availability.

Krishi Sakha provides a unified digital platform to address these challenges using modern technologies.

The platform consists of two main interfaces:

**1. Farmer Interface**

Allows farmers to:
- Monitor real-time soil and environmental conditions.
- Get Machine Learning-based crop recommendations.
- Monitor crop health using satellite images.
- Receive fertilizer recommendations.
- Manage irrigation schedules.
- Register and manage agricultural fields.
- Check live mandi prices.
- Access agricultural news.
- Find nearby agricultural labourers.

**2. Labour Agent Interface**

Allows agricultural service providers to:
- Create and manage their profiles.
- Add available agricultural services.
- Receive farmer service requests.
- Accept or reject requests.
- Manage ongoing jobs.
- Track completed jobs and earnings.

The main objective is to make farming more efficient, accessible, data-driven, and sustainable.

---

## ❗ Problem Statement

Traditional agricultural practices face several challenges:

1. Farmers often struggle to identify suitable crops based on soil and environmental conditions.
2. Manual monitoring of soil moisture, temperature, and humidity is time-consuming.
3. Improper irrigation leads to water wastage.
4. Early identification of crop health problems is difficult.
5. Farmers may not have easy access to reliable agricultural market prices.
6. Finding available agricultural labourers is challenging.
7. Agricultural information is not always easily accessible in regional languages.

**Proposed Solution:**

Krishi Sakha integrates IoT sensors, Machine Learning, satellite monitoring, and web technologies into a single agricultural management platform. It provides real-time information, intelligent recommendations, and digital services to support farmers in making better decisions.

---

## 🎯 Objectives

- Develop an IoT-based agricultural monitoring system.
- Collect real-time environmental data using ESP32 sensors.
- Recommend suitable crops using Machine Learning.
- Analyze crop health using satellite imagery and NDVI.
- Provide intelligent irrigation scheduling.
- Generate soil and crop-specific fertilizer recommendations.
- Provide real-time agricultural market prices.
- Connect farmers with nearby labour service providers.
- Provide agricultural news in English and Kannada.
- Improve agricultural productivity and resource utilization.

---

## ⭐ Key Features

### 👨‍🌾 1. Farmer Dashboard

A centralized dashboard that provides access to all agricultural services.

- Real-time sensor monitoring.
- Crop recommendations.
- Satellite-based crop health monitoring.
- Smart irrigation.
- Fertilizer optimization.
- Field management.
- Live mandi prices.
- Agricultural news.
- Labour marketplace.
- Notifications and analytics.

### 🌡️ 2. Real-Time IoT Sensor Monitoring

The system uses ESP32 and agricultural sensors to collect environmental information.

**Sensors Used:**

| Sensor | Function |
|---|---|
| DHT22 | Measures temperature and humidity |
| Soil Moisture Sensor | Measures water content in soil |
| pH Sensor | Measures soil acidity or alkalinity |
| Rain Sensor | Detects rainfall |

**Features:**

- Real-time sensor readings.
- Automatic data transmission using Wi-Fi.
- 24-hour rolling average aggregation.
- Exponential weighted averages for trend analysis.
- Historical sensor data visualization.
- Automatic dashboard updates.
- Real-time updates using Socket.io.
- Sensor data storage in MongoDB.

### 🛰️ 3. Satellite-Based Crop Monitoring

The system integrates Sentinel-2 satellite imagery through the Sentinel Hub API.

**NDVI – Normalized Difference Vegetation Index**

NDVI is used to analyze vegetation health using satellite imagery.

**Features:**

- Satellite imagery retrieval.
- NDVI-based crop health analysis.
- Identification of healthy, moderate, and stressed zones.
- Field boundary visualization.
- Sensor placement recommendations.
- Interactive maps using Leaflet.
- Historical satellite analysis.

**Crop Health Categories:**

- Healthy – Good vegetation condition.
- Moderate – Average vegetation condition.
- Stressed – Vegetation may require attention.

### 🤖 4. Machine Learning-Based Crop Recommendation

Krishi Sakha uses a Random Forest Classifier to recommend suitable crops based on agricultural parameters.

**Input Parameters:**

- Temperature.
- Humidity.
- Soil moisture.
- Soil pH.
- Rainfall.

**Features:**

- Market-aware crop recommendations.
- Real-time sensor-based predictions.
- 24-hour aggregated sensor data.
- Crop profitability scoring.
- Supply and demand analysis.
- Disease risk prediction.
- Preventive measure recommendations.
- Crop yield estimation.
- Revenue estimation.

**Model Accuracy:** 90.40% testing accuracy.

### 💧 5. Smart Irrigation Management

The irrigation module helps farmers manage water usage efficiently.

**Features:**

- Soil moisture-based recommendations.
- Automated irrigation scheduling.
- Water usage optimization.
- Irrigation timing suggestions.
- Field-wise irrigation schedule management.

The system uses soil moisture information to help determine when irrigation is required.

### 🧪 6. Fertilizer Optimization

Provides fertilizer recommendations based on soil and crop requirements.

**NPK Parameters:**

- Nitrogen (N) – Supports plant and leaf growth.
- Phosphorus (P) – Supports root development.
- Potassium (K) – Supports overall plant health.

**Features:**

- Soil-specific fertilizer recommendations.
- Crop-specific fertilizer suggestions.
- Fertilizer quantity guidance.
- Application timing recommendations.

### 🗺️ 7. Field Management

Allows farmers to register and manage their agricultural fields.

**Field Registration Methods:**

1. Survey number-based registration.
2. GPS-based registration.
3. Manual field registration.

**Additional Features:**

- Automatic soil type detection using coordinates.
- GPS-based field information.
- Field boundary visualization.
- Crop locking mechanism.
- Seasonal crop planning.

### 👷 8. Agricultural Labour Marketplace

Connects farmers with nearby agricultural labour service providers.

**Farmer Features:**

- Search nearby labour agents.
- Search based on service type.
- Search radius up to 100 km.
- View agent ratings and experience.
- Check equipment availability.
- Send labour service requests.
- Track request status.
- View agent contact information after acceptance.
- Get directions to the agent's location.

**Supported Services:**

- Ploughing.
- Sowing.
- Spraying.
- Harvesting.

**Request Status:**

- Pending.
- Accepted.
- Completed.
- Cancelled.

**Labour Agent Features:**

- Profile management.
- Service selection.
- Hourly rate configuration.
- Experience management.
- Equipment information.
- Accept or reject service requests.
- Active job management.
- Earnings tracking.
- Real-time notifications.

### 📈 9. Live Mandi Price Integration

The system integrates the AGMARKNET platform to provide agricultural market price information.

**Features:**

- Real-time government market data retrieval.
- Karnataka APMC price information.
- Crop-wise market prices.
- Historical price trends.
- Multi-crop price comparison.
- 24-hour caching strategy.
- Fallback when the government API is unavailable.

**Data Information:**

- More than 11,251 cached price records.
- 24-hour cache strategy.
- Rate limiting with a minimum 5-second interval between API calls.

### 📰 10. Agricultural News

Provides agricultural news and updates in two languages.

**Supported Languages:**
- English.
- Kannada (ಕನ್ನಡ).

**News Categories:**

- Market updates.
- Weather.
- Crops.
- Government schemes.
- Agricultural alerts.

The application provides links to official information sources such as AGMARKNET, IMD, and PM-KISAN.

### 🔔 11. Notification System

Provides real-time notifications for:

- New labour service requests.
- Service request status changes.
- Weather conditions.
- Crop health alerts.

### 📊 12. Analytics Dashboard

Provides interactive visualizations of historical agricultural data.

**Features:**

- Historical sensor data.
- Temperature trends.
- Humidity analysis.
- Soil moisture trends.
- Time-series visualization.
- Interactive graphs using Recharts.

### 🌐 13. Bilingual Language Support

The application supports complete English and Kannada language switching.

**Features:**

- English/Kannada UI translation.
- Language-aware agricultural news.
- Translated application content.
- Automatic content refresh when switching languages.

---

## 🏗️ System Architecture

The project follows a layered architecture consisting of IoT devices, communication, backend processing, database storage, Machine Learning, and frontend presentation.

### Architecture Layers

**1. Sensor Layer**

Collects agricultural data using ESP32-connected sensors.

**2. Communication Layer**

Uses Wi-Fi to transmit sensor readings to the backend.

**3. Backend Layer**

Uses Node.js and Express.js to receive requests, process data, and communicate with other services.

**4. Database Layer**

MongoDB stores user information, sensor readings, field information, market data, and service requests.

**5. Machine Learning Layer**

Python and Scikit-learn process agricultural data and generate predictions.

**6. Frontend Layer**

React displays real-time information, recommendations, maps, analytics, and agricultural services.

### System Workflow

```text
          AGRICULTURAL FIELD
                  |
                  v
           ESP32 SENSORS
                  |
                  v
          Wi-Fi Communication
                  |
                  v
       NODE.JS + EXPRESS BACKEND
                  |
          +-------+-------+
          |               |
          v               v
       MongoDB        Python ML
          |               |
          |          Random Forest
          |               |
          +-------+-------+
                  |
                  v
           REACT FRONTEND
                  |
          +-------+-------+
          |       |       |
          v       v       v
        Farmer  Agent   Analytics
       Dashboard Portal
```

External services such as Sentinel Hub and AGMARKNET provide satellite and market information.

---

## 🛠️ Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React 18 | User interface development |
| Vite | Frontend development and build tool |
| React Router v6 | Application navigation |
| Tailwind CSS | Styling and responsive design |
| Axios | HTTP requests |
| Socket.io Client | Real-time communication |
| React Hot Toast | Notifications |
| Recharts | Data visualization |
| Lucide React | Icons |
| Leaflet | Interactive maps |
| React-Leaflet | Map integration with React |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | Server-side JavaScript runtime |
| Express.js | Backend API development |
| MongoDB | NoSQL database |
| Mongoose | MongoDB object modeling |
| Socket.io | Real-time communication |
| JWT | Authentication |
| Bcrypt | Password hashing |
| Geolib | Distance calculations |

### Machine Learning and Data Processing

| Technology | Purpose |
|---|---|
| Python | ML implementation |
| Scikit-learn | Machine Learning algorithms |
| Random Forest | Crop recommendation |
| Rasterio | Geospatial data processing |
| Pandas | Dataset processing |
| NumPy | Numerical operations |

### IoT Hardware

| Component | Purpose |
|---|---|
| ESP32 | Microcontroller |
| DHT22 | Temperature and humidity |
| Soil Moisture Sensor | Soil water measurement |
| pH Sensor | Soil pH measurement |
| Rain Sensor | Rainfall detection |
| Wi-Fi | Data transmission |

### External APIs

| API | Purpose |
|---|---|
| Sentinel Hub API | Satellite imagery |
| AGMARKNET API | Agricultural market prices |
| data.gov.in | Government open data |

---

## 🧠 Machine Learning Model

### Algorithm: Random Forest Classifier

Random Forest is a supervised Machine Learning algorithm that combines multiple decision trees to produce a final prediction.

In Krishi Sakha, it is used to recommend suitable crops based on soil and environmental conditions.

### Model Configuration

| Parameter | Value |
|---|---|
| Algorithm | Random Forest Classifier |
| Number of Trees | 2,000 |
| Maximum Depth | Unlimited |
| Criterion | Entropy |
| Class Weighting | Balanced |

### How Random Forest Works

1. Agricultural data is collected.
2. The dataset is provided to the ML model.
3. The model creates multiple decision trees during training.
4. Each decision tree predicts a suitable crop.
5. The individual predictions are combined through voting.
6. The crop with the highest number of votes becomes the final prediction.

### Model Performance

| Evaluation Metric | Result |
|---|---:|
| Training Accuracy (OOB) | 89.83% |
| Testing Accuracy | 90.40% |
| Cross-Validation Accuracy | 89.90% |
| Cross-Validation Standard Deviation | ±0.36% |

### Why Random Forest?

- Combines multiple decision trees.
- Supports classification problems.
- Handles multiple agricultural input features.
- Provides feature importance information.
- Uses voting to generate final predictions.

---

## 📊 Dataset Information

The crop recommendation model uses an agricultural dataset containing 11,500 samples.

| Parameter | Value |
|---|---:|
| Total Samples | 11,500 |
| Training Samples | 9,200 |
| Testing Samples | 2,300 |
| Training Percentage | 80% |
| Testing Percentage | 20% |
| Number of Crops | 22 |
| Original Features | 5 |
| Engineered Features | 6 |
| Total Features | 11 |

### Original Features

| Feature | Description |
|---|---|
| Temperature | Environmental temperature in °C |
| Humidity | Air humidity in percentage |
| Soil Moisture | Soil water content in percentage |
| pH | Soil acidity or alkalinity |
| Rainfall | Rainfall measurement in mm |

### Engineered Features

Feature engineering creates additional useful features from existing inputs.

| Feature | Calculation |
|---|---|
| temp_humidity | Temperature × Humidity |
| temp_rainfall | Temperature × Rainfall |
| moisture_ph | Soil Moisture × pH |
| humidity_moisture | Humidity × Soil Moisture |
| temp_range | Temperature squared |
| water_availability | Average of Soil Moisture and Rainfall |

### Supported Crops

The model supports 22 different crops:

1. Apple
2. Banana
3. Blackgram
4. Chickpea
5. Coconut
6. Coffee
7. Cotton
8. Grapes
9. Jute
10. Kidneybeans
11. Lentil
12. Maize
13. Mango
14. Mothbeans
15. Mungbean
16. Muskmelon
17. Orange
18. Papaya
19. Pigeonpeas
20. Pomegranate
21. Rice
22. Watermelon

### Top Feature Importance

| Feature | Importance |
|---|---:|
| Humidity-Moisture Interaction | 13.20% |
| Water Availability | 12.46% |
| Rainfall | 12.10% |
| Humidity | 11.77% |
| Temperature | 8.66% |

---

## 📁 Project Structure

```text
Krishi-Sakha/
│
├── backend/
│   │
│   ├── models/
│   │   ├── User.js
│   │   ├── SensorData.js
│   │   ├── Field.js
│   │   ├── CropPlan.js
│   │   ├── SatelliteAnalysis.js
│   │   ├── IrrigationSchedule.js
│   │   ├── FertilizerRecommendation.js
│   │   ├── Agent.js
│   │   ├── Request.js
│   │   └── MandiPrice.js
│   │
│   ├── routes/
│   │   ├── auth.js
│   │   ├── sensors.js
│   │   ├── fields.js
│   │   ├── cropPlans.js
│   │   ├── satellite.js
│   │   ├── irrigation.js
│   │   ├── fertilizer.js
│   │   ├── predict.js
│   │   ├── agents.js
│   │   ├── requests.js
│   │   ├── mandi.js
│   │   └── news.js
│   │
│   ├── middleware/
│   │
│   ├── ml/
│   │   ├── train_model_all_crops.py
│   │   ├── predict_crop.py
│   │   ├── market_aware_predictor.py
│   │   ├── random_forest_model.pkl
│   │   ├── label_encoder.pkl
│   │   ├── model_metadata.json
│   │   ├── Crop_recommendation.csv
│   │   ├── confusion_matrix.csv
│   │   ├── graphs/
│   │   └── requirements.txt
│   │
│   ├── satellite_service.py
│   ├── index.js
│   └── package.json
│
├── frontend/
│   │
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.jsx
│   │   │   ├── Card.jsx
│   │   │   ├── Modal.jsx
│   │   │   ├── VoiceAssistant.jsx
│   │   │   └── Loading.jsx
│   │   │
│   │   ├── context/
│   │   │   └── AuthContext.jsx
│   │   │
│   │   ├── pages/
│   │   │   ├── farmer/
│   │   │   │   ├── Dashboard.jsx
│   │   │   │   ├── FieldRegistration.jsx
│   │   │   │   ├── FieldsList.jsx
│   │   │   │   ├── SatelliteMonitoring.jsx
│   │   │   │   ├── SmartIrrigation.jsx
│   │   │   │   ├── FertilizerOptimization.jsx
│   │   │   │   ├── CropRecommendation.jsx
│   │   │   │   ├── Analytics.jsx
│   │   │   │   ├── MandiPrices.jsx
│   │   │   │   ├── News.jsx
│   │   │   │   ├── FindLabour.jsx
│   │   │   │   └── Notifications.jsx
│   │   │   │
│   │   │   ├── agent/
│   │   │   │   ├── Dashboard.jsx
│   │   │   │   ├── AgentProfile.jsx
│   │   │   │   └── ServiceRequests.jsx
│   │   │   │
│   │   │   ├── Login.jsx
│   │   │   └── Signup.jsx
│   │   │
│   │   ├── utils/
│   │   │   ├── api.js
│   │   │   ├── socket.js
│   │   │   └── translations.js
│   │   │
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   └── package.json
│
├── esp32_sensor_client/
│   └── esp32_sensor_client.ino
│
└── README.md
```

---

## ⚙️ Installation and Setup

### Prerequisites

Install the following software before running the project.

| Software | Minimum Requirement |
|---|---|
| Node.js | 16.20.2 or higher |
| MongoDB | 5.0 or higher |
| Python | 3.8 or higher |
| npm | Node package manager |
| Arduino IDE | For ESP32 programming |
| ESP32 | Optional for hardware integration |

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project folder:

```bash
cd Krishi-Sakha
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Install backend dependencies:

```bash
npm install
```

Create the environment configuration file:

```bash
cp .env.example .env
```

Configure the environment variables as described in the next section.

### 3. Install Python Dependencies

Navigate to the ML directory:

```bash
cd ml
```

Install the required Python packages:

```bash
pip install -r requirements.txt
```

Return to the backend directory:

```bash
cd ..
```

### 4. Start MongoDB

Make sure MongoDB is installed and running.

**macOS:**

```bash
brew services start mongodb-community
```

**Linux:**

```bash
sudo systemctl start mongod
```

For Windows, start the MongoDB service through Windows Services or your installed MongoDB setup.

### 5. Start the Backend Server

```bash
npm run dev
```

Backend server:

```text
http://localhost:5001
```

### 6. Frontend Setup

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install frontend dependencies:

```bash
npm install
```

Start the frontend:

```bash
npm run dev
```

Frontend application:

```text
http://localhost:5173
```

### 7. Access the Application

Open your browser and visit:

```text
http://localhost:5173
```

The application should now be accessible locally, provided all required configurations and services are working.

---

## 🔐 Environment Configuration

Create a `.env` file inside the backend directory.

Example:

```env
PORT=5001

MONGODB_URI=mongodb://localhost:27017/smart-agriculture

JWT_SECRET=your-secret-key-here

NODE_ENV=development
```

**Environment Variable Explanation:**

| Variable | Description |
|---|---|
| PORT | Backend server port |
| MONGODB_URI | MongoDB connection string |
| JWT_SECRET | Secret key for JWT authentication |
| NODE_ENV | Application environment |

**Important:**

- Never upload your `.env` file to GitHub.
- Do not expose passwords, API keys, or secret credentials.
- Configure external API credentials according to the corresponding service documentation.
- Use `.env.example` to share configuration variable names without exposing actual secrets.

---

## 🔌 ESP32 Hardware Setup

The ESP32 is responsible for collecting sensor readings and transmitting them to the backend.

### Required Components

- ESP32 development board.
- DHT22 temperature and humidity sensor.
- Soil moisture sensor.
- pH sensor.
- Rain sensor.
- Connecting wires.
- Power supply.

### Setup Instructions

1. Install Arduino IDE.
2. Connect ESP32 to your computer.
3. Open the ESP32 sensor client program.
4. Install the required DHT sensor library.
5. Configure your Wi-Fi credentials.
6. Enter the backend server IP address.
7. Upload the program to ESP32.
8. Open Serial Monitor at 115200 baud.
9. Verify the sensor readings and server connection.

### ESP32 Configuration

```cpp
const char* ssid = "YOUR_WIFI_SSID";

const char* password = "YOUR_WIFI_PASSWORD";

const char* serverUrl =
"http://YOUR_LOCAL_IP:5001/api/sensors/data";
```

Replace the placeholders with your actual Wi-Fi and local backend details.

### Sensor Data Transmission

ESP32 sends sensor readings every 5 seconds.

**API Endpoint:**

```text
POST /api/sensors/data
```

**Example JSON Payload:**

```json
{
  "temperature": 28.5,
  "humidity": 65.3,
  "soilMoisture": 45.2,
  "pH": 6.8,
  "rainLevel": 0,
  "deviceId": "ESP32_SENSOR_001",
  "apiKey": "krishi-sakha-esp32",
  "source": "krishi-sakha"
}
```

The backend receives the readings, stores them in MongoDB, and broadcasts updates to connected clients.

---

## 🔄 Application Workflow

### Farmer Registration

1. Open the application.
2. Select the signup option.
3. Choose the Farmer role.
4. Enter the required information.
5. Register and log in.

### Labour Agent Registration

1. Open the signup page in another browser.
2. Select Labour Agent.
3. Enter profile information.
4. Add available agricultural services.
5. Save the profile.

### Farmer Finds Labour

1. Farmer opens the Find Labour page.
2. Selects the required service.
3. Chooses the search radius.
4. Views nearby labour agents.
5. Selects an agent.
6. Sends a service request.

### Labour Agent Accepts Request

1. Agent receives a real-time notification.
2. Opens the Service Requests page.
3. Reviews the farmer's request.
4. Accepts or rejects the request.
5. After acceptance, contact details become available.
6. The agent can get directions to the farmer's location.
7. The job can be marked as completed.

---

## 🔗 API Documentation

The backend provides REST APIs for different application modules.

### 1. Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/signup` | Register user |
| POST | `/api/auth/login` | Login user |
| GET | `/api/auth/profile` | Get user profile |

### 2. Sensor APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/sensors/latest` | Retrieve latest readings |
| GET | `/api/sensors/history?hours=24` | Retrieve historical data |
| POST | `/api/sensors/data` | Store ESP32 readings |

### 3. Satellite APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/satellite/fetch-data/:fieldId` | Fetch satellite imagery |
| POST | `/api/satellite/analyze-ndvi/:fieldId` | Analyze NDVI |
| GET | `/api/satellite/latest/:fieldId` | Retrieve latest analysis |
| GET | `/api/satellite/history/:fieldId` | Retrieve analysis history |

### 4. Field Management APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/fields` | Get farmer fields |
| POST | `/api/fields/register-by-survey` | Register by survey number |
| POST | `/api/fields/register-by-gps` | Register by GPS |
| POST | `/api/fields/register-manual` | Register manually |
| POST | `/api/fields/detect-soil-type` | Detect soil type |
| PUT | `/api/fields/:fieldId/lock-crop` | Lock crop for season |

### 5. Crop Plan APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/crop-plans` | Create crop plan |
| GET | `/api/crop-plans/:fieldId` | Retrieve crop plans |

### 6. Mandi Price APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/mandi/prices` | Retrieve mandi prices |
| POST | `/api/mandi/refresh` | Refresh market prices |
| GET | `/api/mandi/crops` | Retrieve available crops |

### 7. Agricultural News APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/news/agricultural?language=en` | English news |
| GET | `/api/news/agricultural?language=kn` | Kannada news |
| GET | `/api/news/agricultural?category=market` | Market news |

### 8. Irrigation APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/irrigation/schedule/:fieldId` | Create irrigation schedule |
| GET | `/api/irrigation/schedule/:fieldId` | Retrieve irrigation schedule |

### 9. Fertilizer APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/fertilizer/recommend/:fieldId` | Generate fertilizer recommendations |

### 10. Machine Learning APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/predict/crop` | Crop recommendation |
| POST | `/api/predict/disease` | Disease risk prediction |
| POST | `/api/predict/yield` | Yield prediction |

### 11. Labour Agent APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/agents/nearby?lat=&lng=&radius=50` | Find nearby agents |
| GET | `/api/agents/:id` | Retrieve agent details |
| POST | `/api/agents/register` | Register or update agent |
| GET | `/api/agents/my-profile` | Retrieve agent profile |

### 12. Service Request APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/requests/create` | Create service request |
| GET | `/api/requests/farmer/:farmerId` | Get farmer requests |
| GET | `/api/requests/agent/:agentId` | Get agent requests |
| PUT | `/api/requests/:id/status` | Update request status |
| PUT | `/api/requests/:id/cancel` | Cancel request |

---

## ⚡ Real-Time Communication

Krishi Sakha uses Socket.io for real-time communication between the backend and frontend.

**Real-Time Functionalities:**

- Live ESP32 sensor data updates.
- Automatic dashboard refresh.
- New service request notifications.
- Service request status updates.
- Real-time sensor data broadcasting.
- ESP32 connection status updates.

Socket.io reduces the need for repeated manual page refreshing.

---

## 🗄️ Database Management

The application uses MongoDB as its database and Mongoose as its object modeling tool.

The following models are included in the backend project:

| Model | Purpose |
|---|---|
| User | Stores user information |
| SensorData | Stores sensor readings |
| Field | Stores agricultural field details |
| CropPlan | Stores crop planning information |
| SatelliteAnalysis | Stores satellite analysis information |
| IrrigationSchedule | Stores irrigation schedules |
| FertilizerRecommendation | Stores fertilizer recommendations |
| Agent | Stores labour agent details |
| Request | Stores service requests |
| MandiPrice | Stores cached market prices |

MongoDB stores application information so that users can retrieve their previous records and monitor historical agricultural data.

---

## 🧪 Testing

The project contains testing and verification utilities for different functionalities.

### Sensor Testing

```bash
bash test_esp32_data.sh
```

### Crop Frequency Testing

```bash
bash test_crop_frequency.sh
```

### MongoDB Verification

```bash
bash check_mongodb.sh
```

### Data Storage Verification

```bash
bash verify_data_storage.sh
```

### Mandi Price Testing

Retrieve cotton prices:

```bash
curl "http://localhost:5001/api/mandi/prices?crop=Cotton&location=Hubli"
```

Refresh prices:

```bash
curl -X POST http://localhost:5001/api/mandi/refresh \
-H "Content-Type: application/json" \
-H "Authorization: Bearer YOUR_JWT_TOKEN" \
-d '{"crop": "Cotton", "location": "Hubli"}'
```

### Agricultural News Testing

English news:

```bash
curl "http://localhost:5001/api/news/agricultural?language=en"
```

Kannada news:

```bash
curl "http://localhost:5001/api/news/agricultural?language=kn"
```

Market news:

```bash
curl "http://localhost:5001/api/news/agricultural?category=market&language=en"
```

---

## 🚀 Deployment

The application can be deployed using cloud hosting platforms.

### Backend Deployment

Supported platforms mentioned in the project documentation:

- Render.
- Railway.
- Heroku.

**Steps:**

1. Push the project to GitHub.
2. Connect the repository to the hosting platform.
3. Configure environment variables.
4. Configure the production MongoDB connection.
5. Deploy the backend.
6. Verify the deployed API endpoints.

### Frontend Deployment

Supported platforms:

- Vercel.
- Netlify.

**Steps:**

1. Push the frontend code to GitHub.
2. Connect the repository to the hosting platform.
3. Set the build command:

```bash
npm run build
```

4. Set the output directory:

```text
dist
```

5. Configure the backend API URL:

```env
VITE_API_URL=https://your-backend-url.com/api
```

6. Deploy the frontend.
7. Verify the application and backend connectivity.

---

## ✅ Implemented Features

### Core Functionality

- [x] Farmer and Labour Agent interfaces.
- [x] JWT authentication.
- [x] Role-based access.
- [x] Protected routes.
- [x] Responsive user interface.
- [x] Toast notifications.

### IoT and Real-Time Monitoring

- [x] ESP32 sensor integration.
- [x] Live sensor data transmission.
- [x] WebSocket communication.
- [x] MongoDB sensor data storage.
- [x] Historical sensor visualization.

### Satellite and Geospatial Monitoring

- [x] Sentinel-2 integration.
- [x] NDVI crop health analysis.
- [x] Field boundary visualization.
- [x] Smart sensor placement recommendations.
- [x] Zone-based crop health assessment.

### Machine Learning

- [x] Random Forest crop recommendation.
- [x] 11,500-sample dataset.
- [x] Support for 22 crop types.
- [x] Feature engineering.
- [x] 90.40% testing accuracy.
- [x] Market-aware crop predictions.
- [x] Disease risk prediction.
- [x] Yield estimation.
- [x] Profitability scoring.

### Smart Agriculture

- [x] Multiple field registration methods.
- [x] Soil type detection.
- [x] Crop locking.
- [x] Irrigation scheduling.
- [x] NPK fertilizer recommendations.
- [x] Live mandi price integration.
- [x] Bilingual agricultural news.
- [x] Weather and crop notifications.

### Labour Marketplace

- [x] Location-based agent search.
- [x] Distance calculation.
- [x] Service request management.
- [x] Request status tracking.
- [x] Contact information exchange.
- [x] Real-time notifications.

### Additional Features

- [x] English and Kannada support.
- [x] Market price caching.
- [x] API rate limiting.
- [x] Interactive maps.
- [x] Real-time dashboard updates.

---

## 🔮 Future Enhancements

The following improvements can be added in future versions:

1. **Payment Integration:** Enable online payments for completed agricultural services.
2. **Rating System:** Allow farmers to rate labour agents.
3. **Deep Learning:** Introduce advanced models for improved agricultural predictions.
4. **Crop Disease Detection:** Use CNN-based models to identify diseases from uploaded crop images.
5. **Chat System:** Enable direct communication between farmers and labour agents.
6. **Additional Languages:** Add Hindi, Tamil, and Telugu support.
7. **Mobile Application:** Develop a mobile app using React Native.
8. **Drone Integration:** Use drone imagery for advanced field monitoring.
9. **Blockchain:** Introduce blockchain for agricultural supply chain tracking.
10. **AI Chatbot:** Provide an AI-powered assistant for agricultural queries.
11. **Weather Forecasting:** Integrate weather forecast APIs.
12. **Crop Insurance:** Provide crop insurance recommendations.

---

## 📚 Data Sources

The project uses the following data sources:

| Source | Usage |
|---|---|
| Indian Council of Agricultural Research (ICAR) | Agricultural crop parameters |
| AGMARKNET | Agricultural market price information |
| data.gov.in | Government open datasets |
| Sentinel Hub | Satellite imagery |
| Sentinel-2 | Satellite-based vegetation monitoring |
