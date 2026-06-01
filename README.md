# HealthSync - Patient Health Tracker & AI Assistant

HealthSync is a comprehensive, full-stack AI-powered health monitoring and intelligence application. It features automated patient health tracking, gamified achievement rewards, machine-learning-based disease prediction, and advanced medical report parsing.

Live Demo : https://react-project-228a5.web.app

---

## 🚀 Key Features

### 1. 🩺 AI-Powered Disease Prediction
- Select symptoms from a comprehensive medical database of over 130+ symptoms.
- Run predictions using a locally hosted, pre-trained Random Forest Classifier.
- Extract symptoms from natural language text (e.g., *"I have a severe headache and feel dizzy"*) using Google Gemini AI integration.

### 2. 🔬 Medical Report Analyzer (OCR + AI)
- Upload medical reports in **PDF** or **Image** formats (PNG, JPG, JPEG).
- Extract raw text automatically using **PyTesseract (OCR)** and **PyPDF2**.
- Deep-analyze reports with Google Gemini to identify **key findings**, **abnormal values**, and provide structured **lifestyle and dietary recommendations**.

### 3. 🤖 AI Health Assistant
- Interactive chat interface powered by the **Gemini Flash** model.
- Provides general health advice, wellness tips, and information with automatically appended medical disclaimers.

### 4. 📊 Health Tracker & Dashboard
- Track vital daily metrics: **Steps**, **Water Intake (L)**, **Sleep Hours**, and **Weight (kg)**.
- Automated **BMI Calculation** with visual classification badges (Underweight, Normal, Overweight, Obese).
- View historic trends and logs visualized with **Chart.js**.
- Export comprehensive personal health reports as structured **PDFs** using `jsPDF` and `jspdf-autotable`.

### 5. 🏆 Gamification & Security
- **Points & Streaks**: Earn points for tracking daily habits and maintaining streaks.
- **Achievements**: Unlock rewards (e.g. *"First Prediction"* or *"Report Analyzer"*).
- **Two-Factor Authentication (2FA)**: High-security TOTP/QR-code-based 2FA powered by Firebase Firestore.

---

## 🛠 Tech Stack

### Frontend (React & Firebase)
- **Core**: React.js (v19)
- **State & Routing**: React Router DOM (v7)
- **Authentication**: Firebase Authentication (Email/Password, Google Auth, Custom 2FA)
- **Database**: Firebase Cloud Firestore
- **Styling**: Vanilla CSS with modern Glassmorphism, tailored HSL color palettes, and dark mode support.
- **Visualization & PDF**: Chart.js, jsPDF, Lucide React

### Backend (Python & Flask)
- **Core**: Flask & Flask-CORS (serving API on port `5000`)
- **Machine Learning**: Scikit-Learn (Random Forest model loaded from `.pkl` files), NumPy, Pandas
- **OCR & Document Extraction**: PyPDF2, Pillow (PIL), PyTesseract
- **Generative AI**: Google Generative AI Python SDK (Gemini Flash Model)
- **Server**: Gunicorn (for production Docker container)

---

## ⚙️ Setup and Installation

### Prerequisites
- **Node.js** (v18+)
- **Python** (v3.10+)
- **Tesseract OCR Engine** installed locally (if running the backend OCR features outside of Docker).
  - *Windows*: Install to `C:\Program Files\Tesseract-OCR`
  - *macOS/Linux*: Install via `brew install tesseract` or `apt-get install tesseract-ocr`

---

### 1. Backend Setup (`health-tracker-backend`)

1. Navigate to the backend directory:
   ```bash
   cd health-tracker-backend
   ```

2. Create a virtual environment and activate it:
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. Install required Python packages:
   ```bash
   pip install -r requirements.txt
   ```

4. Configure your environment variables:
   Create a `.env` file in the `health-tracker-backend` directory and add your Google Gemini API key:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

5. Run the development server:
   ```bash
   python app.py
   ```
   *The Flask app will run locally on `http://127.0.0.1:5000`.*

---

### 2. Frontend Setup (`health-tracker-frontend`)

1. Navigate to the frontend directory:
   ```bash
   cd ../health-tracker-frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure Firebase and Environment Variables:
   Add/Update your configuration inside `src/firebase/firebase.js` with your Firebase Web App credentials.

4. Create a `.env` file to set the development port (optional):
   ```env
   PORT=3002
   ```

5. Run the frontend development server:
   ```bash
   npm start
   ```
   *The application will open on `http://localhost:3002`.*

---

## 🚢 Deployment

### Backend Deployment (Docker & Render)
The backend is packaged with a `Dockerfile` for easy containerized deployments (e.g. Render, Railway, or Fly.io).

1. The Docker container automatically installs system-level `tesseract-ocr` and dependencies.
2. Link your GitHub repository to your **Render** Web Service.
3. Configure the environment variable `GEMINI_API_KEY` on Render's dashboard.
4. Render will automatically build the image and expose the public backend API endpoint (e.g., `https://[your-app-name].onrender.com`).

### Frontend Deployment (Firebase Hosting)
1. Add `.env.production` inside the `health-tracker-frontend` folder pointing to your live backend:
   ```env
   REACT_APP_API_URL=https://[your-backend-name].onrender.com
   ```
2. Build the optimized production assets:
   ```bash
   npm run build
   ```
3. Deploy to Firebase:
   ```bash
   npx firebase deploy --only hosting
   ```
