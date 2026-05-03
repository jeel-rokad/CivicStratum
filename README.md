# 🏛️ CivicStratum

**CivicStratum** is a professional-grade, non-partisan web application designed for election process education, simulation, and predictive analysis. It empowers campaign managers, political analysts, and civic tech professionals with data-driven insights and a robust simulation environment.

---

## 🚀 Live Demo
**URL:** `[https://civicstratum-id.web.app](https://civicstratum-id.web.app)` *(Replace with your actual Firebase Hosting URL)*

---

## 🛠 Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React 18, Vite, Tailwind CSS, Recharts, Framer Motion |
| **Backend** | Google Cloud Run (FastAPI/Python), Cloud Functions (2nd Gen) |
| **Database** | Firestore (Native Mode), BigQuery (Analytics) |
| **Auth** | Firebase Authentication (OAuth & Custom Claims) |
| **AI** | Vertex AI / OpenAI via Cloud Functions |
| **Storage** | Firebase Storage (Data uploads & Reports) |
| **CI/CD** | GitHub Actions / Google Cloud Build |

---

## 🌟 Core Modules

### 1. Command Center (Dashboard)
A real-time overview of the election cycle. Includes an interactive timeline of filing deadlines, voter registration cutoffs, and election milestones. Feature-rich widgets display turnout projections and event countdowns.

### 2. CivicGuide AI Assistant
A floating AI expert (powered by Gemini/GPT-4) trained on election law and procedural FAQs. 
*   **Capabilities:** Explains Ranked-Choice Voting, Ballot Curing, and state-specific legal deadlines.
*   **Source:** Uses a RAG (Retrieval-Augmented Generation) pattern with a Firestore-based knowledge base.

### 3. Election Simulation Engine
A high-performance Python-based engine running on Cloud Run for complex voting scenarios.
*   **Methods:** FPTP, Ranked-Choice (RCV), Approval, and Proportional Representation.
*   **Data:** Import custom `.csv` or `.json` voter demographics to see instant results and redistribution charts.

### 4. Probabilistic Predictor
A Bayesian forecasting tool that combines historical BigQuery data with real-time polling inputs. 
*   **What-if Scenarios:** Adjust sliders for turnout, economic indicators, and swing-voter shifts to see live impact on vote share confidence intervals.

---

## 📦 Installation & Local Development

### Prerequisites
*   Node.js (v18+)
*   Python (3.10+)
*   Firebase CLI
*   Google Cloud SDK

### 1. Clone the repository
```bash
git clone https://github.com/your-username/CivicStratum.git
cd CivicStratum
```

### 2. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

### 3. Backend Setup (Local Emulator)
```bash
# Set up Python environment
cd functions
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Start Firebase Emulators (Firestore, Auth, Functions, Storage)
firebase emulators:start
```

---

## ☁️ Deployment

### 1. Google Cloud Configuration
Enable the following APIs in your GCP Console:
*   Cloud Run
*   Secret Manager
*   Cloud Functions
*   Vertex AI (if using Gemini)

### 2. Secret Management
Add your AI API keys to Google Secret Manager:
```bash
echo -n "YOUR_API_KEY" | gcloud secrets create AI_API_KEY --data-file=-
```

### 3. Deploy Backend (Cloud Run)
```bash
gcloud run deploy simulation-engine --source ./backend --region us-central1
```

### 4. Deploy Frontend & Functions
```bash
firebase deploy
```

---

## 🔒 Security & Roles
CivicStratum uses **Firebase Custom Claims** to enforce permissions:
*   **Admin:** Full access to edit milestones and manage audit logs.
*   **Analyst:** Can run/save simulations and access the Predictor module.
*   **Viewer:** Read-only access to the Dashboard and AI Assistant.

---

## 📄 License
Distributed under the MIT License. See `LICENSE` for more information.

---

## 🤝 Contact
**CivicStratum Dev Team**  
*Built for the 2026 Election Cycle.*  
