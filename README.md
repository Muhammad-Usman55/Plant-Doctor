# 🌿 Plant Disease Detection System

A full-stack Machine Learning web application that identifies plant diseases from leaf images using a Convolutional Neural Network (CNN). The original project reports 97% validation accuracy; this figure has not been independently reproduced.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)
![React](https://img.shields.io/badge/React-19-61DAFB.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688.svg)

## ✨ Features

- **AI-Powered Detection:** Deep learning CNN model trained on 70,000+ images
- **Model Evaluation:** Reported 97% validation accuracy across 38 classes
- **Modern UI:** Plant-themed design with smooth animations
- **Drag & Drop:** Easy image upload with preview
- **Real-time Results:** Fast predictions with confidence scores
- **Responsive Design:** Works on desktop and mobile devices
- **14 Plant Species:** Comprehensive coverage of common crops

## 🛠️ Technology Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | React 19, Vite 7, CSS3 Animations |
| **Backend** | FastAPI, Uvicorn, Python 3.8+ |
| **ML Engine** | TensorFlow/Keras |
| **Image Processing** | Pillow, NumPy |

## 🌱 Supported Plants & Diseases

The model can detect **38 different classes** across **14 plant species**:

| Plant | Diseases Detected |
|-------|-------------------|
| Apple | Apple Scab, Black Rot, Cedar Apple Rust, Healthy |
| Blueberry | Healthy |
| Cherry | Powdery Mildew, Healthy |
| Corn | Cercospora Leaf Spot, Common Rust, Northern Leaf Blight, Healthy |
| Grape | Black Rot, Esca (Black Measles), Leaf Blight, Healthy |
| Orange | Huanglongbing (Citrus Greening) |
| Peach | Bacterial Spot, Healthy |
| Pepper | Bacterial Spot, Healthy |
| Potato | Early Blight, Late Blight, Healthy |
| Raspberry | Healthy |
| Soybean | Healthy |
| Squash | Powdery Mildew |
| Strawberry | Leaf Scorch, Healthy |
| Tomato | Bacterial Spot, Early Blight, Late Blight, Leaf Mold, Septoria Leaf Spot, Spider Mites, Target Spot, Yellow Leaf Curl Virus, Mosaic Virus, Healthy |

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- A Node.js version supported by Vite 7 (20.19+ or 22.12+)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Muhammad-Usman55/Plant-Doctor.git
   cd Plant-Doctor
   ```

2. **Set up Python virtual environment**
   ```bash
   python -m venv .venv
   
   # Windows
   .venv\Scripts\activate
   
   # Linux/macOS
   source .venv/bin/activate
   ```

3. **Install Python dependencies**
   ```bash
   pip install fastapi uvicorn tensorflow pillow numpy python-multipart
   ```

4. **Install frontend dependencies**
   ```bash
   cd frontend
   npm install
   ```

5. **Build the frontend**
   ```bash
   npm run build
   cd ..
   ```

### Model files (required for real predictions)

Extract `best_model.zip` into the repository root and ensure the resulting file is named `best_model.keras`. Alternatively, extract `my_cnn_model.zip` and ensure `my_cnn_model.h5` is in the root. The backend attempts these files in that order.

**Important:** If the real model cannot load, the backend uses randomized mock predictions. Any response with `mock: true` is a demonstration only and must not be interpreted as a genuine prediction. Even real-model predictions are not a substitute for expert agricultural assessment.

### Running the Application

**Start the server:**
```bash
cd backend
python main.py
```

The application will be available at `http://localhost:8000`

### Development Mode

For development with hot-reload:

**Terminal 1 - Backend:**
```bash
cd backend
uvicorn main:app --reload --port 8000
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```

Frontend dev server runs at `http://localhost:5173`

## 📡 API Reference

### Predict Disease

```http
POST /predict
```

**Request:**
- Content-Type: `multipart/form-data`
- Body: `file` - Image file (JPEG, PNG)

**Response:**
```json
{
  "class": "Tomato___Late_blight",
  "plant": "Tomato",
  "disease": "Late blight",
  "confidence": 0.97,
  "mock": false
}
```

## API Smoke Test

With the backend running at `http://localhost:8000`, open a second terminal in the repository root (using the same Python environment):

```bash
python -m pip install requests
python backend/test_api.py
```

The script generates a random RGB image, uploads it to `/predict`, and prints the response and a basic check for the `class` and `confidence` fields. It verifies connectivity and response structure only; it does not measure model accuracy or confirm that the real model loaded. Inspect `mock` in the response before interpreting any prediction.

## 📁 Project Structure

```
Plant-Doctor/
├── backend/
│   ├── main.py              # FastAPI server & model inference
│   └── test_api.py          # API tests
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ImageUpload.jsx
│   │   │   ├── PredictionResult.jsx
│   │   │   └── About.jsx
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── best_model.zip           # Model archive; extract before use
├── my_cnn_model.zip         # Legacy model archive
├── plant-diseases-detection-cnn-97-acc.ipynb  # Training notebook
├── IMPLEMENTATION.md        # Detailed implementation docs
└── README.md
```

## 🧠 Model Architecture

The CNN model was trained using TensorFlow/Keras with the following characteristics:

- **Input Shape:** 150x150x3 (RGB images)
- **Training Data:** ~70,000 augmented images
- **Reported Validation Accuracy:** 97% (not independently reproduced)
- **Output:** 38 disease classes

For detailed training information, see the [Jupyter notebook](plant-diseases-detection-cnn-97-acc.ipynb).

## 🎨 UI Features

- **Animated Interface:** Smooth CSS animations and transitions
- **Plant-Themed Design:** Natural green color palette
- **Glass Morphism:** Modern card designs with blur effects
- **Visual Feedback:** Loading animations and scan effects
- **Health Indicators:** Color-coded results (green/red pulse)

## 📝 License

No standalone LICENSE file was found in the current repository root. Confirm the applicable license with the maintainer before redistributing the code or model.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 🙏 Acknowledgments

- Dataset: [New Plant Diseases Dataset (Augmented)](https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset)
- Model training inspired by various Kaggle notebooks on plant disease detection

---

<p align="center">Made with 💚 for healthy plants</p>
