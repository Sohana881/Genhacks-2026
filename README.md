# 🌫️ HAWA MODE
### Don't Just Find the Fastest Route. Find the Cleaner One.

**Health-Aware Navigation | Pollution Exposure Optimization | AI + Machine Learning | Intelligent Routing**

[🚀 Live Demo](https://hawa-mode.amplify.app/) · [💻 GitHub Repository](https://github.com/tejaswee-06/Hawa_Mode)

---

## 🏆 Hackathon: GenHacks 2026

**Project:** Hawa Mode  
**Category:** AI / ML · Sustainability · Smart Mobility · HealthTech  
**Team:** TWOPOINTERS (`TKDKVG`)

### Team Members
- **Tejaswee Premchand Rajput** — Team Lead
- **Rahul Sharma** — Team Member
- **Sohana Pilli** — Team Member

---

## 🚨 The Problem

Traditional navigation applications optimize primarily for one thing: **time to destination**.

But what about the air commuters breathe along the way?

Especially in cities like Mumbai, commuters face several challenges:

- The shortest route may pass through highly polluted traffic corridors.
- City-wide AQI readings don't accurately represent pollution exposure across individual streets.
- Commuters cannot easily compare travel time against pollution exposure.
- Departure timing is rarely optimized for cleaner air.
- Existing navigation systems don't adequately communicate environmental health risks during everyday travel.

The fundamental question:

> **What if your navigation app could help you reach your destination while breathing in less pollution?**

---

## 💡 Our Solution

**Hawa Mode** is an intelligent, health-aware navigation platform that goes beyond conventional shortest-path navigation.

It combines real-world environmental data, machine learning workflows, geospatial analysis and advanced pathfinding algorithms to help commuters make pollution-conscious travel decisions.

Our core principle:

> **The fastest route is not always the safest route to breathe.**

### What Hawa Mode Offers

- 🗺️ Interactive navigation with fastest vs. cleanest route comparison.
- 🧭 Exposure-weighted A* pathfinding.
- 📍 Inverse Distance Weighting (IDW) for spatial pollution estimation.
- ⏱️ Sliding Window algorithm for optimized departure-time recommendations.
- 🧠 ML-assisted PM2.5 prediction workflows.
- 💬 Natural-language pollution and route advisories.
- 🎙️ Voice-based route briefings.
- 🌍 Real-world geospatial and environmental datasets.
- 📊 Reproducible 100-route simulation benchmark.

---

## 🎯 How It Works

Hawa Mode transforms environmental information into actionable navigation recommendations.

```text
REAL-WORLD ENVIRONMENTAL DATA
            ↓
     DATA PROCESSING
            ↓
   SPATIAL INTERPOLATION
            ↓
     PM2.5 ESTIMATION
            ↓
    EXPOSURE PREDICTION
            ↓
   EXPOSURE-WEIGHTED A*
            ↓
  FASTEST VS CLEANEST ROUTES
            ↓
 DEPARTURE TIME OPTIMIZATION
            ↓
    COMMUTER ADVISORY
```

The routing engine uses deterministic algorithms to calculate routes and exposure scores. AI-assisted components communicate the results in an understandable format.

---

## 🗺️ Commuter Experience

### User Journey

1. Open Hawa Mode.
2. Select an origin and destination.
3. Choose a preferred departure window.
4. Retrieve available air-quality and forecast information.
5. Calculate routes using weighted A*.
6. Compare the fastest and cleanest routes.
7. Review estimated PM2.5 exposure.
8. Explore recommended departure windows.
9. Access pollution advisories and voice briefings.
10. Make an informed travel decision.

### Key Features

**1. Fastest vs. Cleanest Navigation**

Compare conventional time-prioritized routing against exposure-prioritized routing using an interactive map.

**2. Pollution Exposure Estimation**

Estimate PM2.5 exposure across different road segments rather than relying exclusively on a single city-wide AQI value.

**3. Smart Departure-Time Optimization**

Identify potentially lower-exposure departure windows using forecast information and a sliding window algorithm.

**4. Intelligent Commuter Advisories**

Translate route comparisons and environmental information into understandable recommendations.

**5. Voice-Based Guidance**

Provide audio briefings to make environmental information more accessible without requiring commuters to continuously inspect charts.

---

## 🧭 Exposure-Aware Routing Engine

Traditional shortest-path algorithms prioritize distance or travel duration.

Hawa Mode introduces environmental exposure as an additional routing consideration.

We use **Weighted A\*** to balance estimated travel time against PM2.5 exposure.

```text
ORIGIN + DESTINATION
         ↓
   LOAD ROAD GRAPH
         ↓
 ATTACH PM2.5 WEIGHTS
         ↓
   WEIGHTED A* SEARCH
         ↓
  ┌───────────────┐
  │               │
  ▼               ▼
FASTEST ROUTE  CLEANEST ROUTE
  │               │
  └───────┬───────┘
          ↓
   COMPARE RESULTS
```

This allows commuters to understand the trade-off between reaching their destination quickly and potentially reducing pollution exposure.

---

## 📍 Spatial Air-Quality Interpolation

Environmental monitoring stations are geographically sparse compared with the density of urban road networks.

Hawa Mode applies **Inverse Distance Weighting (IDW)** to estimate pollution concentrations between monitoring locations.

```text
CPCB MONITORING DATA
         +
OPEN-METEO FORECASTS
         ↓
INVERSE DISTANCE WEIGHTING
         ↓
SPATIAL PM2.5 ESTIMATION
         ↓
ROAD-SEGMENT EXPOSURE
         ↓
ROUTE SCORING
```

Nearby monitoring observations receive greater influence than distant observations, enabling spatial estimates across road corridors.

---

## ⏱️ Optimal Departure Window

Pollution levels can vary throughout the day.

Leaving slightly earlier or later may help commuters avoid periods of elevated pollution.

Hawa Mode applies a **Sliding Window algorithm** across available forecast intervals.

```text
AIR-QUALITY FORECAST SERIES
           ↓
    SLIDING WINDOW SCAN
           ↓
 COMPARE EXPOSURE INTERVALS
           ↓
 IDENTIFY LOWER-EXPOSURE
      DEPARTURE WINDOW
```

The objective is to provide commuters with an additional decision-making factor beyond route selection.

---

## 🧠 AI & Machine Learning

Hawa Mode integrates machine learning workflows with deterministic routing and geospatial analysis.

### ML Components
- Python-based PM2.5 prediction workflows.
- Environmental data preprocessing.
- Feature preparation and analysis.
- Integration of forecast and monitoring information.

### Intelligent Advisory Layer

Environmental and routing outputs are translated into natural-language commuter advisories.

The objective is to make technical environmental information understandable and actionable.

**Important architectural distinction:** Machine learning supports environmental estimation, deterministic algorithms handle route computation, and the advisory layer communicates the resulting information.

---

## 📊 Reproducible Benchmark Suite

Hawa Mode includes a reproducible **100-route simulation benchmark**.

Instead of relying exclusively on selected demonstrations, the benchmark compares conventional fastest routes against exposure-aware routes.

```text
100 SIMULATED ORIGIN-DESTINATION PAIRS
                 ↓
       FASTEST ROUTE BASELINE
                 VS
        HAWA MODE ROUTING
                 ↓
       TRAVEL TIME COMPARISON
                 +
      POLLUTION EXPOSURE COMPARISON
                 ↓
       REPRODUCIBLE RESULTS
```

This provides a structured way to evaluate route trade-offs across multiple simulated journeys.

---

## 🌍 Real-World Datasets

Hawa Mode uses publicly available environmental and geospatial data.

| Dataset | Purpose |
|---|---|
| OpenStreetMap | Road networks and street graph topology |
| Open-Meteo | Air-quality and environmental forecasts |
| CPCB | Ground-level pollution monitoring records |

---

## 🛠️ Technology Stack

### Frontend
- React.js
- JavaScript
- Interactive Leaflet Maps
- HTML5 / CSS3

### Backend & Processing
- Python
- FastAPI
- REST APIs
- Data processing and integration

### Algorithms & DSA
- Weighted A* Search
- Inverse Distance Weighting (IDW)
- Sliding Window Algorithm
- Graph-based pathfinding

### AI / ML
- Python ML workflows
- PM2.5 prediction
- Environmental data processing
- Natural-language advisories

### Geospatial & Environmental Data
- OpenStreetMap
- Open-Meteo
- CPCB

### Evaluation
- 100-route simulation benchmark
- Route comparison
- Pollution exposure analysis

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    U[Commuter] --> FE[Hawa Mode Frontend]
    FE --> API[Backend API]

    OSM[OpenStreetMap] --> GRAPH[Road Graph]
    OM[Open-Meteo] --> AQI[Environmental Data]
    CPCB[CPCB Records] --> AQI

    GRAPH --> ROUTE[Routing Engine]
    AQI --> IDW[IDW Interpolation]
    IDW --> ROUTE

    ML[ML Prediction Workflows] --> ROUTE

    ROUTE --> ASTAR[Weighted A*]
    ASTAR --> COMP[Fastest vs Cleanest Comparison]

    COMP --> TIME[Departure Optimization]
    COMP --> ADV[Commuter Advisory]
    TIME --> FE
    ADV --> FE
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.x
- Node.js and npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/tejaswee-06/Hawa_Mode.git
cd Hawa_Mode
```

### 2. Explore the Project

Inspect the frontend, backend, Python modules, machine learning notebooks and associated configuration files.

### 3. Install Dependencies

Install the dependencies listed in the respective frontend and backend dependency files.

### 4. Configure Environment

Configure the required API endpoints and environmental data integrations using the project's environment configuration.

### 5. Run Locally

Start the backend and frontend using their respective development commands.

---

## ▶️ Live Demo

Experience Hawa Mode:

**https://hawa-mode.amplify.app/**

### Demo Workflow

1. Open the application.
2. Select an origin and destination.
3. Explore available route comparisons.
4. Review estimated pollution exposure.
5. Examine departure-time recommendations.
6. Explore commuter advisories and voice guidance.

---

## 🌟 What Makes Hawa Mode Different?

Conventional navigation asks:

**How quickly can I get there?**

Hawa Mode asks:

- How polluted is the route?
- Is there a cleaner alternative?
- How much additional travel time does that alternative require?
- Could changing my departure time reduce exposure?
- How can I understand these trade-offs without interpreting complex environmental data?

The differentiator is the integration of:

- Deterministic graph-based routing.
- Environmental exposure estimation.
- Real-world pollution datasets.
- Machine learning workflows.
- Departure-time optimization.
- Actionable commuter guidance.

Hawa Mode makes environmental health a meaningful part of everyday navigation.

---

## 🎯 Our Vision

We envision a future where navigation applications consider not just where people travel, but also the environmental conditions they experience along the way.

From conventional shortest-path navigation to intelligent, health-aware mobility.

**HAWA MODE**

*Don't just chase the fastest ETA.*

*See the air along your route.*

*Choose the cleaner way home.*

---

**Built with ❤️ by Team TWOPOINTERS**

Tejaswee Premchand Rajput · Rahul Sharma · Sohana Pilli

**GenHacks 2026**
