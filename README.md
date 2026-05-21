<img width="1056" height="581" alt="image" src="https://github.com/user-attachments/assets/1354d64d-765a-4036-b25c-a532aef49993" />
UPI Fraud Detection System
A comprehensive machine learning-based system for detecting fraudulent transactions in UPI (Unified Payments Interface) payment networks. This project combines advanced ML algorithms, real-time monitoring, and interactive visualization to provide a robust fraud detection solution.
Features
Real-time Transaction Monitoring: Analyze transactions as they occur to detect suspicious patterns
Multi-model Ensemble Detection: Combines multiple ML models for higher accuracy
Interactive Dashboard: Visualize fraud patterns and system performance metrics
API Integration: Easy integration with existing payment systems
Graph Neural Networks: Detect complex fraud patterns and collusion networks
Explainable AI: Understand why transactions are flagged as fraudulent
Scalable Architecture: Designed to handle high transaction volumes
Technologies Used
Machine Learning: scikit-learn, XGBoost, LightGBM
Deep Learning: PyTorch, Graph Neural Networks
API Framework: FastAPI
Frontend: HTML, CSS, JavaScript
Visualization: Interactive charts and graphs
Deployment: Docker, Kubernetes support
Monitoring: Prometheus, Grafana integration
Getting Started
Prerequisites
Python 3.8+
pip package manager
Virtual environment (recommended)
Installation
Clone the repository
git clone https://github.com/yourusername/upi-fraud-detection.git
cd upi-fraud-detection
Create and activate a virtual environment (optional but recommended)
python -m venv .venv
# On Windows
.venv\Scripts\activate
# On Unix or MacOS
source .venv/bin/activate
Install dependencies
pip install -r requirements-fixed.txt
Running the System
Basic Mode
Run the basic fraud detection system:

python quick_start.py
Frontend Dashboard
Start the frontend dashboard:

python frontend/server.py
Advanced Mode
For advanced features and models:

python advanced_quick_start.py
System Architecture
The system consists of several components:

Data Ingestion Layer: Processes incoming transaction data
Feature Engineering: Extracts and transforms relevant features
Model Ensemble: Multiple models working together for detection
Decision Engine: Makes the final fraud determination
API Layer: Exposes functionality to external systems
Dashboard: Visualizes results and system performance
Future Enhancements
Federated learning for privacy-preserving fraud detection
Blockchain integration for immutable audit trails
Advanced anomaly detection with reinforcement learning
Mobile app for alerts and notifications
Integration with additional payment platforms
Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

Structure
The project directory is organised as follows:

├── advanced_quick_start.py     # Advanced system startup
├── quick_start.py              # Basic system startup
├── frontend/                   # Frontend web interface
│   ├── server.py               # Frontend server
│   ├── index.html              # Main HTML page
│   ├── script.js               # Frontend JavaScript
│   └── styles.css              # CSS styles
├── dashboard/                  # React dashboard
│   ├── src/                    # React source code
│   └── public/                 # Public assets
├── models/                     # ML model files
│   ├── gnn/                    # Graph Neural Network models
│   ├── tabular/                # Tabular data models
│   └── sequence/               # Sequence models
├── serving/                    # Model serving components
│   └── models/                 # Model implementations
├── data/                       # Data storage
├── config/                     # Configuration files
├── docs/                       # Documentation
├── tests/                      # Test files
└── infra/                      # Infrastructure code
    └── k8s/                    # Kubernetes configurations
  Screenshots
API Documentation
<img width="1060" height="554" alt="image" src="https://github.com/user-attachments/assets/90c41171-ac56-4ee5-b21b-26d3c1c82eb8" />


API Endpoints
<img width="1044" height="565" alt="image" src="https://github.com/user-attachments/assets/f5804cfc-e0f2-45c2-80f4-9548270f2389" />


Dashboard Overview
<img width="1051" height="556" alt="image" src="https://github.com/user-attachments/assets/60b4107d-d1e6-4019-8f75-9d5ff240eba4" />


Real-time Transactions
<img width="1034" height="543" alt="image" src="https://github.com/user-attachments/assets/a36c3e4d-e175-4584-8978-ce48fb84c44e" />


Fraud Detection Trends
<img width="1040" height="546" alt="image" src="https://github.com/user-attachments/assets/380f16ad-595c-4887-94b7-2083fb135cea" />



