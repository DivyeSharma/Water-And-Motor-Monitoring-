# Water Quality Monitoring and Motor Control System

An integrated, AI-powered solution designed for simultaneous environmental monitoring and industrial asset management. This system leverages IoT data and Machine Learning to assess water safety and predict motor health in real-time.

## 🌟 Key Features

### 💧 Water Quality Monitoring
- **Real-time Assessment**: Analyzes pH, Hardness, Sulfate, and Turbidity.
- **AI Classification**: Predicts water potability for Drinking, Household, or Irrigation use.
- **Contamination Detection**: Identifies sudden spikes in pollutants using anomaly detection.

### ⚙️ Motor Health Monitoring
- **Predictive Maintenance**: Tracks Temperature, Vibration, Voltage, and Noise to predict potential failures.
- **Health Scoring**: Provides a comprehensive health score and failure probability.
- **Autonomous Safety**: Includes an automatic motor shutdown mechanism for critical fault conditions (e.g., overheating or extreme vibration).

### 📊 Dashboard & Visualization
- **Live Data Stream**: Real-time graphs powered by Chart.js.
- **AI Insights**: Detailed maintenance recommendations and risk level assessments.
- **Alert System**: Visual and logged alerts for all critical threshold breaches.

## 🛠️ Tech Stack

- **Backend**: Python, Flask
- **Machine Learning**: XGBoost, Scikit-learn (Random Forest, MLP, Isolation Forest)
- **Frontend**: HTML5, CSS3, JavaScript, Bootstrap 5, Chart.js
- **Data Handling**: Pandas, NumPy

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- pip

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/DivyeSharma/Water-And-Motor-Monitoring-.git
   cd Water-And-Motor-Monitoring-
   ```

2. **Set up a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install flask pandas scikit-learn xgboost requests
   ```

### Running the Project

1. **Start the Flask Application**:
   ```bash
   python app.py
   ```
   The dashboard will be available at `http://127.0.0.1:5000`.

2. **Start the IoT Simulator** (Optional, for live data):
   ```bash
   python iot_simulator.py
   ```

## 📈 System Architecture

The system follows a modular architecture:
1. **Data Acquisition Layer**: Collects data from sensors or the IoT simulator.
2. **Processing Layer**: Flask backend processes data using trained AI models.
3. **Presentation Layer**: Responsive web dashboard for real-time monitoring and control.

## 📝 License
Distributed under the MIT License.

## 👥 Contributors
- **Divye Sharma** - Lead Developer
