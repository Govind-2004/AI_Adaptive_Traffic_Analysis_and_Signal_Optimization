# AI Adaptive Traffic Analysis and Signal Optimization

An intelligent traffic-management system that combines **Computer Vision, Machine Learning, Traffic Simulation, and Adaptive Signal Control** to analyze traffic conditions and optimize traffic signal timing.

---

##  Overview

Traditional traffic signals generally operate using fixed timing plans and may not respond effectively to changing traffic conditions.

This project develops an **AI-driven adaptive traffic analysis and signal optimization system** that:

* Detects and tracks vehicles from traffic videos
* Estimates vehicle count, queue length, and average speed
* Determines the current traffic state
* Calculates congestion levels
* Predicts short-term future queue length using Machine Learning
* Uses predicted traffic conditions to support adaptive signal control
* Evaluates signal-control strategies using **SUMO traffic simulation**

### Overall Workflow

```text
Traffic Video
      ↓
Vehicle Detection
      ↓
Vehicle Tracking
      ↓
Traffic Metrics
      ↓
Traffic State
      ↓
Feature Engineering
      ↓
ML Queue Prediction
      ↓
Adaptive Signal Controller
      ↓
SUMO / TraCI Simulation
      ↓
Performance Evaluation
```

---

##  Features

### Computer Vision

* Vehicle detection using YOLO
* Multi-object vehicle tracking
* Vehicle counting
* Region of Interest (ROI) assignment
* Queue estimation
* Average speed estimation
* Traffic-state generation
* Four-direction traffic analysis

### Machine Learning

* Traffic feature engineering
* Congestion-score calculation
* Short-term queue prediction
* Random Forest regression
* Model comparison
* Model evaluation
* Feature-importance analysis
* Exported prediction model

### Traffic Simulation

* SUMO-based traffic simulation
* TraCI integration
* Multiple traffic-demand scenarios
* Adaptive traffic signal control
* AI vs traditional signal-control comparison

---

##  Tech Stack

| Category             | Technologies               |
| -------------------- | -------------------------- |
| Programming Language | Python                     |
| Computer Vision      | OpenCV, YOLO / Ultralytics |
| Object Tracking      | Multi-object tracking      |
| Data Processing      | Pandas, NumPy              |
| Machine Learning     | Scikit-learn               |
| ML Model             | Random Forest Regression   |
| Model Persistence    | Joblib                     |
| Traffic Simulation   | SUMO                       |
| Simulation Interface | TraCI                      |
| Visualization        | Matplotlib, Seaborn        |
| Development          | Jupyter Notebook, Kaggle   |
| Version Control      | Git, GitHub                |

---

##  System Architecture

```text
                 ┌─────────────────────┐
                 │    Traffic Video    │
                 └──────────┬──────────┘
                            ↓
                 ┌─────────────────────┐
                 │  Vehicle Detection  │
                 │      YOLO           │
                 └──────────┬──────────┘
                            ↓
                 ┌─────────────────────┐
                 │ Vehicle Tracking    │
                 └──────────┬──────────┘
                            ↓
              ┌─────────────────────────────┐
              │      Traffic Metrics        │
              │                             │
              │ • Vehicle Count             │
              │ • Queue Length              │
              │ • Average Speed             │
              │ • Traffic State             │
              └──────────────┬──────────────┘
                             ↓
                 ┌─────────────────────┐
                 │ Feature Engineering │
                 └──────────┬──────────┘
                            ↓
                 ┌─────────────────────┐
                 │ Random Forest Model  │
                 │ Queue Prediction     │
                 └──────────┬──────────┘
                            ↓
                 ┌─────────────────────┐
                 │ Signal Controller    │
                 └──────────┬──────────┘
                            ↓
                 ┌─────────────────────┐
                 │    SUMO / TraCI     │
                 └──────────┬──────────┘
                            ↓
                 ┌─────────────────────┐
                 │    Evaluation       │
                 └─────────────────────┘
```

---

## 📂 Repository Structure

```text
AI_Adaptive_Traffic_Analysis_and_Signal_Optimization/
│
├── backend/
│   └── Backend components
│
├── frontend/
│   └── Frontend components
│
├── cv/
│   ├── config/
│   ├── detection/
│   ├── tracking/
│   ├── traffic/
│   ├── models/
│   ├── notebook/
│   ├── src/
│   ├── videos/
│   └── README.md
│
├── ml/
│   ├── traffic_prediction.py
│   ├── feature_engineering.py
│   ├── congestion_score.py
│   ├── traffic_prediction_rf.pkl
│   └── README.md
│
├── data_contracts/
│   └── Data exchange structures
│
├── evaluation/
│   └── Evaluation scripts
│
├── shared/
│   └── Shared components
│
├── scripts/
│   └── Supporting scripts
│
├── docs/
│   └── Project documentation
│
├── sumo/
│   ├── *.sumocfg
│   ├── *.rou.xml
│   ├── *.nod.xml
│   ├── *.edg.xml
│   └── scenario_F_traditional_vs_ai.py
│
├── LICENSE
└── README.md
```

---

##  Computer Vision Pipeline

The Computer Vision module processes traffic videos and generates structured traffic-state information.

```text
Input Traffic Video
        ↓
Vehicle Detection
        ↓
Vehicle Tracking
        ↓
ROI Assignment
        ↓
Vehicle Counting
        ↓
Speed Estimation
        ↓
Queue Estimation
        ↓
Traffic State Generation
```

The CV pipeline analyzes traffic from four directions and generates traffic-state information for downstream ML and signal-control components.

### CV Output

The pipeline generates information such as:

* Vehicle count
* Queue length
* Average speed
* Traffic density
* Traffic state
* Direction-wise traffic information

---

##  Machine Learning Pipeline

The Machine Learning module predicts the approximate queue length expected around **30 seconds into the future**.

### ML Workflow

```text
Traffic State
      ↓
Data Preparation
      ↓
Feature Engineering
      ↓
Congestion Score
      ↓
Random Forest Regression
      ↓
Predicted Queue Length
      ↓
Signal Controller
```

### Features Used

The deployed model uses the following traffic features:

| Feature            | Description                  |
| ------------------ | ---------------------------- |
| `vehicles`         | Current vehicle count        |
| `queue_length`     | Current queue length         |
| `average_speed`    | Current average speed        |
| `count_trend`      | Change in vehicle count      |
| `queue_trend`      | Change in queue length       |
| `speed_trend`      | Change in average speed      |
| `avg_count_20s`    | Recent average vehicle count |
| `avg_queue_20s`    | Recent average queue length  |
| `avg_speed_20s`    | Recent average speed         |
| `congestion_score` | Calculated congestion score  |
| `is_green`         | Current signal state         |

---

## 📊 Model Development

The ML module evaluates different regression algorithms:

* Linear Regression
* Random Forest
* Gradient Boosting
* Tuned Random Forest
* XGBoost

The final prediction model uses **Random Forest Regression**.

### Model Evaluation

The current model-development workflow reports:

```text
R² Score : 0.7709
RMSE     : 1.9457
```

Additional evaluation includes:

* Mean Absolute Error (MAE)
* RMSE
* R² Score
* Feature importance
* Queue-group error analysis

---

##  Congestion Estimation

The system calculates an interpretable congestion score using:

```text
Queue Length       → 45%
Vehicle Count      → 30%
Average Speed      → 25%
```

The score is normalized between **0 and 1**.

Traffic conditions are classified as:

```text
0.00 ─────────────── 1.00

LOW       MEDIUM       HIGH
```

This congestion information is used alongside the ML prediction to understand current traffic conditions.

---

##  SUMO Simulation

The project uses **SUMO (Simulation of Urban MObility)** to evaluate traffic-signal strategies in a controlled environment.

The repository contains multiple traffic scenarios, including:

* Low traffic
* Balanced traffic
* Heavy North-South traffic
* Heavy East-West traffic
* Traffic surge scenarios
* AI vs traditional signal-control scenarios

### Simulation Workflow

```text
Traffic Scenario
       ↓
SUMO Simulation
       ↓
Traffic State
       ↓
ML Prediction
       ↓
Adaptive Signal Control
       ↓
Traffic Performance
       ↓
Evaluation
```

---

##  Data Flow

```text
┌──────────────┐
│ Traffic      │
│ Video        │
└──────┬───────┘
       ↓
┌──────────────┐
│ Computer     │
│ Vision       │
└──────┬───────┘
       ↓
┌──────────────┐
│ Traffic      │
│ State        │
└──────┬───────┘
       ↓
┌──────────────┐
│ Feature      │
│ Engineering  │
└──────┬───────┘
       ↓
┌──────────────┐
│ ML Queue     │
│ Prediction   │
└──────┬───────┘
       ↓
┌──────────────┐
│ Adaptive     │
│ Signal       │
│ Controller   │
└──────┬───────┘
       ↓
┌──────────────┐
│ SUMO / TraCI │
└──────┬───────┘
       ↓
┌──────────────┐
│ Evaluation   │
└──────────────┘
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Govind-2004/AI_Adaptive_Traffic_Analysis_and_Signal_Optimization.git
```

### 2. Navigate to the Project

```bash
cd AI_Adaptive_Traffic_Analysis_and_Signal_Optimization
```

### 3. Install Python Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn opencv-python ultralytics joblib
```

### 4. Install SUMO

SUMO is required for the traffic simulation and signal-control components.

---

##  Usage

### Run Computer Vision Pipeline

```bash
python -m cv.src.main_cv
```

The CV pipeline processes the traffic videos and generates traffic-state outputs.

### Run Machine Learning

The ML components are located inside:

```text
ml/
```

Use the ML scripts/notebooks for:

* Data preparation
* Feature engineering
* Model training
* Model evaluation
* Prediction
* Model export

### Run SUMO Simulation

Use the configuration files inside:

```text
sumo/
```

to run the required traffic scenarios.

---

##  Results

### Computer Vision

The system generates:

* Vehicle detections
* Vehicle tracks
* Vehicle counts
* Queue estimates
* Average speed
* Direction-wise traffic states

### Machine Learning

The ML system provides:

* Congestion score
* Traffic features
* Future queue prediction
* Random Forest model

### Simulation

The simulation module supports:

* Adaptive signal-control experiments
* Traditional signal-control comparison
* Multiple traffic scenarios
* AI vs traditional performance evaluation

---

##  Limitations

* CV calibration depends on the camera angle.
* Different traffic-camera viewpoints may require new ROI calibration.
* Traffic videos are not stored directly in the repository because of their large size.
* ML performance depends on the quality and distribution of training data.
* SUMO represents simulated traffic conditions and may not completely represent real-world traffic.
* Real-world traffic-signal deployment requires additional hardware and safety validation.

---

##  Future Improvements

* Improve vehicle detection under heavy occlusion.
* Improve vehicle tracking robustness.
* Automate ROI and camera calibration.
* Expand the traffic-state dataset.
* Improve short-term queue prediction.
* Add more intersections and traffic scenarios.
* Improve adaptive signal-control algorithms.
* Implement real-time CV-to-SUMO integration.
* Develop a real-time traffic monitoring dashboard.
* Test the system using larger real-world datasets.
* Explore edge-device deployment.

---


##  Contributors

* **Aswin**
* **Govind Vijay**
* **Jyothish**
* **Layana Kooli**



---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
