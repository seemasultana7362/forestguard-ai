# ForestGuard AI

<a href="https://img.shields.io/badge/python-v3.8+-blue.svg"><img alt="Python" src="https://img.shields.io/badge/python-v3.8+-blue.svg" /></a>
<a href="https://img.shields.io/badge/license-MIT-green.svg"><img alt="License" src="https://img.shields.io/badge/license-MIT-green.svg" /></a>

An AI-powered forest monitoring and analysis system designed to detect forest health, vegetation patterns, and environmental changes using satellite imagery and machine learning.

## 📋 Table of Contents

- [Features](#-features)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Quick Start](#-quick-start)
- [API Documentation](#-api-documentation)
- [Configuration](#-configuration)
- [Development](#-development)
- [Docker Deployment](#-docker-deployment)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Features

- **Vegetation Analysis**: NDVI (Normalized Difference Vegetation Index) calculation for forest health monitoring
- **Geospatial Processing**: Advanced geo-utilities for coordinate transformation and spatial analysis
- **Image Preprocessing**: Automated preprocessing pipeline for satellite imagery
- **ML Inference**: Real-time predictions using trained deep learning models
- **RESTful API**: Easy-to-use endpoints for predictions and analysis
- **Docker Support**: Containerized deployment for scalability

## 📁 Project Structure

```
forestguard-ai/
├── app/
│   ├── main.py              # Flask application entry point
│   ├── routes/
│   │   └── predict.py       # Prediction endpoints
│   ├── services/
│   │   ├── inference.py     # ML model inference logic
│   │   ├── ndvi.py          # NDVI calculation algorithms
│   │   └── preprocess.py    # Image preprocessing pipeline
│   └── utils/
│       └── geo.py           # Geospatial utilities
├── scripts/
│   └── download_data.py     # Dataset download utility
├── data/                    # Data directory
├── requirements.txt         # Python dependencies
├── Dockerfile              # Container configuration
├── docker-compose.yml      # Multi-container orchestration
└── README.md              # This file
```

## 🚀 Installation

### Prerequisites

- Python 3.8+
- pip or conda
- Docker & Docker Compose (optional, for containerized deployment)

### Local Setup

1. Clone the repository:
```bash
git clone https://github.com/seemasultana7362/forestguard-ai.git
cd forestguard-ai
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## ⚡ Quick Start

### Running Locally

1. Navigate to the project directory and activate the virtual environment (if not already done)

2. Start the Flask application:
```bash
python app/main.py
```

The API will be available at `http://localhost:5000`

### Using Docker

1. Build and run with Docker Compose:
```bash
docker-compose up --build
```

2. Access the application at `http://localhost:5000`

## 📚 API Documentation

### Prediction Endpoint

**POST** `/predict`

Make predictions on forest imagery.

**Request Body:**
```json
{
  "image_path": "path/to/image.tif",
  "band_config": {
    "red": 3,
    "nir": 4
  }
}
```

**Response:**
```json
{
  "ndvi": 0.65,
  "health_status": "healthy",
  "confidence": 0.92
}
```

## ⚙️ Configuration

Environment variables can be set in a `.env` file:

```env
FLASK_ENV=development
MODEL_PATH=models/forest_model.h5
LOG_LEVEL=INFO
DATA_PATH=data/
```

## 🛠 Development

### Project Services

- **inference.py**: Handles model loading and predictions
- **ndvi.py**: Computes vegetation indices and health metrics
- **preprocess.py**: Normalizes and prepares satellite imagery
- **geo.py**: Manages coordinate systems and spatial operations

### Running Tests

```bash
python -m pytest tests/ -v
```

## 🐳 Docker Deployment

### Build Image

```bash
docker build -t forestguard-ai:latest .
```

### Run Container

```bash
docker run -p 5000:5000 forestguard-ai:latest
```

### Docker Compose

```bash
docker-compose up -d
```

View logs:
```bash
docker-compose logs -f
```

Stop containers:
```bash
docker-compose down
```

## 📥 Data Management

### Download Datasets

```bash
python scripts/download_data.py --region [region_name] --date-range [YYYY-MM-DD:YYYY-MM-DD]
```

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📧 Contact & Support

For questions or support, please open an issue on GitHub.

---

**ForestGuard AI** - Protecting forests with intelligence 🌲🤖